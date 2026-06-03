---
title: LSP Semantic Diagnostics Integration
created: 2026-05-20
updated: 2026-05-31
type: concept
tags: [lsp, lint, diagnostics, file-operations, windows-cmd-shim]
source_files:
  - agent/lsp/
  - tools/file_operations.py
verified_against: hermes-agent HEAD (2026-05-31, eb3cf9750)
---

# LSP Semantic Diagnostics Integration (v0.14.0)

v0.13.0 added **basic post-write lint** to `write_file` / `patch`: pure syntax checks for Python / JSON / YAML / TOML. v0.14.0 uses `agent/lsp/` to **upgrade it to true semantic-level diagnostics** — running a real language server subprocess (pyright / gopls / rust-analyzer / typescript-language-server, etc.) and feeding `textDocument/publishDiagnostics` into the lint delta.

```
┌─────────────────────────────────────────┐
│ FileOperations._check_lint_delta(path)  │
└──────┬──────────────────────────────────┘
       │
       ├─ git workspace?                    no → fall back to original in-process syntax check
       │       yes
       ▼
   agent.lsp.get_service()
       │
       ▼
   service.touch_file(path)              ── notify the LSP daemon "I just changed this file"
   service.diagnostics_for(path)         ── get the latest diagnostics (pyright has batched N ms)
       │
       ▼
   diff vs pre-change diagnostics
       │
       ▼
   "newly introduced" errors → inject a footer for the agent to see
```

---

## 1. Key Design: git-workspace gating

Source: `agent/lsp/__init__.py:1`.

> LSP is **gated on git workspace detection** — if the agent's cwd is inside a git repository, LSP runs against that workspace; otherwise the file_operations layer falls back to its existing in-process syntax checks. This keeps users on user-home cwd's (e.g. Telegram gateway chats) from spawning daemons they don't need.

**Why git?**

- An LSP daemon is heavy — slow to start, memory-hungry, and needs an indexer. Running it in `$HOME` is a waste of resources.
- Code editing usually happens inside a git repo.
- Using the git root as the workspace boundary is naturally reasonable (pyright / gopls both index from the git root by default).

If the cwd is not inside a git repo, the `enabled_for(path)` of the service returned by `agent.lsp.get_service()` is always False, and FileOperations falls back to the old path (pure `ast.parse` / `json.loads` / `yaml.safe_load` / `tomli.loads`).

---

## 2. Module Structure

```
agent/lsp/
├── __init__.py        # public API: get_service(), enabled_for(), touch_file(), diagnostics_for()
├── cli.py             # hermes lsp subcommand (manual toggle / list)
├── client.py          # a single LSP client (per-language)
├── eventlog.py        # event log for debugging
├── install.py         # auto-install LSP servers (pip / npm / cargo)
├── manager.py         # manage the client pool (lazy spawn / per-workspace)
├── protocol.py        # LSP JSON-RPC protocol frames
├── range_shift.py     # shift diagnostic line numbers after patch changes a file
├── reporter.py        # render into agent footer text
├── servers.py         # per-language server config (pyright / gopls / ...)
└── workspace.py       # git root detection + workspace tracking
```

---

## 3. Public API

```python
from agent.lsp import get_service

svc = get_service()
if svc and svc.enabled_for(path):
    await svc.touch_file(path)
    diags = svc.diagnostics_for(path)
```

The call site is in `tools/file_operations.py:FileOperations._check_lint_delta` — called once after each `write_file` or `patch` completes.

---

## 4. Delta, Not Full

LSP diagnostics are a list for **the entire file** — it reports all 10 pre-existing type errors regardless. To avoid noise, you must compute a **delta**:

```
before_write = diagnostics_for(path)        # before the write
... write_file or patch executes ...
after_write  = diagnostics_for(path)        # after the write
new_errors   = after_write - before_write   # newly added only
```

Plus `range_shift.py` handles the "patch moved line numbers" case — it shifts "pre-change errors" by the number of lines added/removed by the patch, then computes the set difference.

Only errors genuinely **introduced by this change** enter the agent footer.

---

## 5. The Footer the Agent Sees

After writing a file each turn, the tool message the agent receives appends something like:

```
─── lint diagnostics (lsp/pyright) ───
hermes_state.py:142:12  error  "self.foo" is unknown attribute on type "AIAgent"
hermes_state.py:198:5   error  Type "int | None" is not assignable to parameter "size" of type "int"
2 new diagnostics introduced by this write.
```

The agent's next-turn system note also contains a verifier footer of "what files were written last turn, how many lint errors were added" (an independent v0.14.0 feature, see changelog section 11). The combination lets the agent **discover its own mistakes immediately**.

---

## 6. Server Configuration

Source: `agent/lsp/servers.py`. For each language:

```python
ServerSpec(
    name="pyright",
    cmd=["pyright-langserver", "--stdio"],
    languages={"python"},
    install_hint="pip install pyright",
    autoinstall=False,    # do not auto-install; prompt the user
    settings={...},       # initializationOptions
)
```

Default coverage:

| Language | Server |
|------|--------|
| Python | pyright |
| TypeScript / JavaScript | typescript-language-server |
| Go | gopls |
| Rust | rust-analyzer |
| Ruby | solargraph |
| ... (expanding over time) | |

**If not installed, skip** — Hermes does not force installation. `hermes lsp install <server>` goes through the helper path in `install.py`.

---

## 7. Invariants

- The LSP daemon always starts inside a **git workspace**; non-git paths fall back to the old lint.
- Diagnostics are always presented to the agent as a **delta** (only the errors newly added by this write).
- LSP server failure / absence → fall back to in-process syntax checks, **without blocking** write_file / patch.
- The daemon is **per-workspace**: multiple file writes within the same repo share one process; switching to another repo starts a second one.
- There is a reasonable await between `touch_file` → `diagnostics_for` (to let the LSP indexer produce the latest diagnostics).

---

## 8. Relationship to Existing Lint

| Write path | before v0.13.0 | v0.13.0 | v0.14.0 |
|---------|-------------|---------|---------|
| `write_file` | no lint | basic syntax (Python/JSON/YAML/TOML pure syntax) | the above + LSP semantics |
| `patch` | no lint | basic syntax delta | the above + LSP semantic delta + range_shift |
| `terminal` writing a file | no lint | none | none (terminal file writes do not go through FileOperations) |

---

## 9. Verification

```
agent/lsp/__init__.py:1-30             docstring (rationale for the git-gate design)
agent/lsp/manager.py                   client pool / per-workspace
agent/lsp/workspace.py                 git root detection
agent/lsp/range_shift.py               line-number shift after patch
agent/lsp/servers.py                   per-language ServerSpec
tools/file_operations.py               _check_lint_delta call site
website/docs/user-guide/features/lsp.md  user documentation
```

## 10. 2026-05-31 Increment — Windows .cmd shim Double Fix

### `fix(lsp): handle Windows .cmd shims in LSP process spawn` (`296fcdfa5`)

- `asyncio.create_subprocess_exec` on Windows **cannot directly execute** `.cmd / .bat` — `CreateProcess` expects a PE executable, and a batch shim raises `WinError 193 (%1 is not a valid Win32 application)`.
- Affected LSP servers: the npm-installed family such as `intelephense` / `typescript-language-server`, for which npm auto-generates `.cmd` shim entrypoints on Windows.
- **Fix**: probe the path suffix before spawning; `.cmd / .bat` go through `subprocess.create_subprocess_shell(...)` (via `cmd.exe`) instead of exec.

### `fix(lsp): detect Windows wrapper binaries in installer probes` (`460771bf0`)

- The binary-existence probe in `agent/lsp/install.py` originally checked only suffix-less files; on Windows the binary is actually named `<name>.exe` or `<name>.cmd`.
- **Fix**: probe-sweep `[name, name+".exe", name+".cmd", name+".bat", name+".ps1"]`.
- The accompanying `agent/lsp/cli.py` also appends the wrapper suffix to the `which`-equivalent output path, so users see the full path.

Test `tests/agent/lsp/test_install_and_lint_fixes.py:+41` lines of coverage.
