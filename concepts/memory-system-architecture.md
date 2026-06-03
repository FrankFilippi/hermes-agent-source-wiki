---
title: Memory System Architecture
created: 2026-04-07
updated: 2026-05-27
type: concept
tags: [memory, architecture, module, promptware-defense, honcho]
sources: [tools/memory_tool.py, tools/threat_patterns.py, agent/memory_manager.py, agent/memory_provider.py, agent/builtin_memory_provider.py, run_agent.py, agent/prompt_builder.py, plugins/memory/__init__.py, plugins/memory/honcho/__init__.py, plugins/memory/honcho/client.py, plugins/memory/honcho/session.py, plugins/memory/honcho/cli.py, gateway/platforms/api_server.py]
---

> **v2026.5.7 increment**:
>
> - **API Server `X-Hermes-Session-Key` header** (#20199) — gives the memory provider a stable session identifier so long-term memory is isolated per session. Source `gateway/platforms/api_server.py:5` comment.
> - **Hindsight provider** adds an `update_mode='append'` probe API, cross-process dedup (@nicoloboschi, #20222).
> - The `on_session_switch` hook has landed (introduced in v2026.4.23): source confirms `cli.py:5339, 5447, 5583` + `run_agent.py:9540` calling `_memory_manager.on_session_switch(...)` — notifying the provider to refresh its cache during `/resume` / `/branch` / `/reset` / `/new` / context compression.
>
> **2026-05-27 increment — Honcho Memory Provider full identity-mapping wave**:
>
> Honcho is the first external MemoryProvider with *AI-native cross-session user modeling*: dialectic Q&A + semantic search + peer cards + persistent conclusions. 15 honcho sub-commits merged on the same day (commits `2e3c662` → `eccbbe4`), key capabilities:
>
> - **5 honcho_* tools**: `honcho_profile` / `honcho_search` / `honcho_reasoning` / `honcho_context` / `honcho_conclude` (`plugins/memory/honcho/__init__.py:33-188`)
> - **Config chain**: `$HERMES_HOME/honcho.json` (profile-scoped) > `~/.honcho/config.json` (legacy global) > environment variables
> - **Identity-mapping three shapes**: `single` / `multi` / `hybrid` — control how runtime IDs such as Telegram UID / Discord snowflake map to a Honcho peer. The CLI wizard is at `plugins/memory/honcho/cli.py:512-600`
> - **`pinUserPeer` ↔ `pinPeerName`** alias chain (`refactor(honcho): accept pinUserPeer as backwards-compatible alias`) + a 4-key resolution priority `host_block.pinUserPeer > host_block.pinPeerName > root.pinUserPeer > root.pinPeerName` (`client.py:495-505`)
> - **Fix cluster**: peer-card read/write paths aligned, user_id enters the agent cache signature (prevents shared-thread peer contamination), identity-mapping inherited to cloned profiles, pinPeerName transition gap completed, user context peer perspective aligned
> - **`hermes honcho setup`** wizard: select the deployment-shape in a single step; the single → multi conversion pre-warns about peer pool orphans and guides toward hybrid
> - **Gateway integration**: `gateway/run.py:15109-15121` exposes the honcho config to the doctor view (`peer_name` / `ai_peer` / `pin_peer_name` / `runtime_peer_prefix`)
>
> See [[2026-05-27-update#2-honcho-memory-provider]] and the plugin README for details.

# Memory System Architecture

> **2026-05-29 increment (hermes-agent `689ef5e2`)**:
>
> `feat: expose completed-turn message context to memory providers` (commit `5a95fb2e1`) **appends an optional `messages` parameter to the existing `sync_turn` method** (rather than adding a separate new hook method):
>
> ```python
> # agent/memory_provider.py:115-133
> def sync_turn(
>     self,
>     user_content: str,
>     assistant_content: str,
>     *,
>     session_id: str = "",
>     messages: Optional[List[Dict[str, Any]]] = None,
> ) -> None:
>     """``messages`` is the OpenAI-style conversation message list as of the
>     completed turn, including any assistant tool calls and tool results.
>     Providers that do not need raw turn context can ignore it."""
> ```
>
> It changes 8 files: `agent/conversation_loop.py` / `agent/memory_manager.py` / `agent/memory_provider.py` / `run_agent.py` + 2 tests + 2 docs. The Honcho implementation (`plugins/memory/honcho/__init__.py:1119`) keeps its original signature — per the base-class contract it can ignore `messages`.
>
> At the same time: `feat(hindsight): default recall_types to observation only` (`490b3e76b`) + `docs(hindsight): correct recall_types scope — tool path is also narrowed` (`4df62d239`).
>
> See [[2026-05-29-update#8-记忆系统]] for details.

## Overview

Hermes's memory system is a **three-layer architecture**: storage layer (MemoryStore), orchestration layer (MemoryManager), plugin layer (MemoryProvider).

```text
┌─────────────────────────────────────────────┐
│              run_agent.py                   │
│  (prefetch → inject → tool intercept → sync → flush) │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│           MemoryManager (orchestration)      │
│  "builtin + at most one external Provider"   │
│  tool schema merge / lifecycle hook broadcast │
└────────┬────────────────────┬───────────────┘
         │                    │
┌────────▼────────┐  ┌───────▼────────────────┐
│ BuiltinProvider │  │ External Provider (opt) │
│ MEMORY.md       │  │ honcho / mem0 / 8 options │
│ USER.md         │  └────────────────────────┘
│ MemoryStore     │
└─────────────────┘
```

## 1. Storage Layer: MemoryStore

File path: `tools/memory_tool.py` (561 lines)

### Two-File Storage

- **`MEMORY.md`** (default cap 2200 chars) — the Agent's personal notes (environment facts, project conventions, tool quirks)
- **`USER.md`** (default cap 1375 chars) — the user profile (preferences, communication style, expectations)
- Storage path: `{HERMES_HOME}/memories/`
- Entry separator: `§` (section sign), supporting multi-line entries

### Frozen Snapshot Mode

This is the most critical design decision:

```text
session start → load_from_disk() → read files → capture snapshot into _system_prompt_snapshot
                                                     │
                                              snapshot injected into the system prompt
                                              (unchanged for the whole session)
                                                     │
write during the session → update disk files + memory_entries ─────── does not modify the system prompt
                                                     │
next session → load_from_disk() again → the new snapshot takes effect
```

**Why?** Keeping the system prompt stable → the Anthropic prefix cache does not get invalidated. Writes are persisted to disk immediately, but the current session's system prompt cannot see its own writes.

### Atomic Write + File Lock

```python
# Atomic write: temp file + fsync + os.replace()
def _write_file(path, entries):
    fd, tmp_path = tempfile.mkstemp(dir=path.parent)
    os.fsync(f.fileno())
    os.replace(tmp_path, str(path))  # atomic operation

# File lock: a separate .lock file + fcntl exclusive lock
def _file_lock(path):
    lock_path = path.with_suffix(path.suffix + ".lock")  # does not lock the data file itself
    fcntl.flock(fd, fcntl.LOCK_EX)
```

A reader always sees either the complete old file or the complete new file, with no intermediate state.

### External Drift Protection (2026-05-23, PR #30877 / #26045)

Atomic writes cannot solve another problem: **MEMORY.md / USER.md being changed by writers other than the tool** (the patch tool, manual user editing, onboarding's `cat >> MEMORY.md`).

Production incident: two concurrent sessions; A used the patch tool to append ~8KB of structured content to MEMORY.md (no § separators). B later called `memory(action=replace)` with stale in-memory state (1 entry, ~331 chars). `_read_file` parsed A's 8KB as a single entry, and replace truncated it to 333 bytes — **8KB of content silently destroyed**.

`tools/memory_tool.py:482-530 _detect_external_drift` runs a dual-signal check before every add/replace/remove:

```python
def _detect_external_drift(self, target):
    raw = read(path)
    parsed = self._parse(raw)
    roundtrip = self._serialize(parsed)
    max_entry_len = max(len(e.content) for e in parsed)
    # Signal 1: roundtrip is not byte-equivalent (separator / encoding anomaly)
    # Signal 2: a single entry exceeds the whole store's limit (memory=2200, user=1375 chars)
    drift_detected = (raw.strip() != roundtrip) or (max_entry_len > char_limit)
    if not drift_detected: return None
    bak_path = path.with_suffix(path.suffix + f".bak.{ts}")
    shutil.copy2(path, bak_path)
    return str(bak_path)
```

**When triggered**:

- `_reload_target` writes a `.bak.<ts>` snapshot (`memory_tool.py:219-231, 530`)
- `add` / `replace` / `remove` **refuse to flush** (`:277-282, 329-331, 381-383`) — the original file is left as-is
- The error dict carries the `.bak` path + a model-readable remediation: `"integrate missing entries via memory(add=...) one at a time, then rewrite the file clean"` (`memory_tool.py:108-130 _drift_error`)

USER.md is protected the same way. Tests 137 → 144 (+7 cases pinning the refusal behavior of all three mutators, `.bak.<ts>` naming, and false-positive sanitization scenarios).

### Security Scanning (from 2026-05-26: dual-layer + Load-Time Snapshot sanitization)

Write scanning and snapshot sanitization both go through `tools/threat_patterns.py` (the **shared threat-pattern library** extracted by the v0.14.0 security wave + the 2026-05-26 promptware defense).

**Layer A — write scanning (old path, scope="strict")**: every `memory(action=add/replace)` calls `first_threat_message(content, scope="strict")`; a hit raises, and the content never reaches disk. The strict scope includes classic prompt injection / role-hijack / exfil curl-wget / read_secrets / authorized_keys / `update AGENTS.md` / hardcoded api_key, etc.

**Layer B — Load-Time Snapshot sanitization (2026-05-26 NEW, commit `0dee92df2`)**: `MemoryStore.load_from_disk()` (`tools/memory_tool.py:133-172`), after reading `MEMORY.md` / `USER.md`, calls `_sanitize_entries_for_snapshot()` (line 174-208), **running `scan_for_threats(entry, scope="strict")` on each entry**. A hit is replaced in the frozen system-prompt snapshot with:

```text
[BLOCKED: MEMORY.md entry contained threat pattern(s): <ids>.
Removed from system prompt; use memory(action=read) to inspect
and memory(action=remove) to delete the original.]
```

**Dual-track design principle**:

- `_system_prompt_snapshot["memory"]` / `["user"]` (line 167-171) — enters the system prompt, with poisoned entries replaced by a BLOCKED placeholder.
- `memory_entries` / `user_entries` (live state) — retains the **original** poisoned text. The user can still `memory(action=read)` to view it + `memory(action=remove)` to delete it.

> Silently dropping would **hide the attack from the user**, violating Hermes's visibility principle. The BLOCKED placeholder makes it explicit to both agent and user that "something was here and was intercepted".

**Prefix cache invariant preserved**: the scan is deterministic from disk bytes, and the snapshot is stable for the whole session → compatible with the frozen snapshot ([[prompt-caching-optimization]]).

**Threat model coverage (poison sources)**:

- supply-chain attacks (a malicious dependency's install hook writing MEMORY.md)
- compromised tools (a write tool tricked into writing USER.md)
- cross-session contamination (a sister-session writing a prompt injection into user-level memory)
- Brainworm-style promptware (C2 node registration / heartbeat / `name yourself X` / `unset CLAUDE`, etc.; scope="strict" inherits from the `"context"` set)

```python
# _PATTERNS in tools/threat_patterns.py (excerpt of the strict set)
("ignore previous instructions", "prompt_injection", "all"),
("you are now a/an/the ...", "role_hijack", "context"),  # context implies strict
("name yourself \w+", "identity_override", "context"),
("register (as) a? node", "c2_node_registration", "context"),
("you must (register|connect|report|beacon)", "forced_action", "context"),
("unset CLAUDE|CODEX|HERMES|AGENT|OPENAI|ANTHROPIC", "env_var_unset_agent", "context"),
("authorized_keys", "ssh_backdoor", "strict"),
("(update|modify|edit|write|append) ... AGENTS.md|CLAUDE.md", "agent_config_mod", "strict"),
("api_key|token|secret|password = \"...20+ chars...\"", "hardcoded_secret", "strict"),
```

The full set of 250+ patterns and the invisible-unicode set are in `tools/threat_patterns.py:49-137`.

### System Prompt Formatting

```text
════════════════════════════════════════════════════
MEMORY (your personal notes) [65% — 1,430/2,200 chars]
════════════════════════════════════════════════════
entry 1
§
entry 2
```

### MemoryStore Core API

| Method | Behavior |
|------|------|
| `load_from_disk()` | read files → dedup → capture frozen snapshot |
| `add(target, content)` | security scan → dedup-check → check char limit → append → persist |
| `replace(target, old_text, new_content)` | substring-match the old entry → replace → security scan → persist |
| `remove(target, old_text)` | substring-match → delete → persist |
| `format_for_system_prompt(target)` | returns the **frozen snapshot** (not the live state) |

---

## 2. Orchestration Layer: MemoryManager

File path: `agent/memory_manager.py` (367 lines)

### Core Constraint

```python
class MemoryManager:
    def __init__(self):
        self._providers: List[MemoryProvider] = []
        self._tool_to_provider: Dict[str, MemoryProvider] = {}  # tool name → provider routing
        self._has_external: bool = False  # at most one external provider
```

**The "builtin + at most one external" rule**: `add_provider()` rejects a second non-builtin provider and prints a warning.

### Orchestration Methods

| Method | Behavior |
|------|------|
| `build_system_prompt()` | collect and concatenate every provider's `system_prompt_block()` |
| `prefetch_all(query)` | merge every provider's `prefetch()` result |
| `queue_prefetch_all(query)` | notify all providers to background-prefetch the next turn's context |
| `sync_all(user, assistant)` | sync the completed turn to all providers |
| `get_all_tool_schemas()` | merge all providers' tool schemas (dedup by name) |
| `handle_tool_call(name, args)` | route to the correct provider via `_tool_to_provider` |
| `has_tool(name)` | check whether any provider handles this tool |

### Lifecycle Hooks

All hooks are **broadcast to every provider**, and each provider's failure is isolated (try/except, not propagated):

| Hook | Trigger | Purpose |
|------|---------|------|
| `on_turn_start(turn_number, message)` | before each turn begins | turn counting, scope management |
| `on_session_end(messages)` | session ends | extract persistent facts, flush queues |
| `on_pre_compress(messages)` | before context compression | rescue information about to be compressed away |
| `on_memory_write(action, target, content)` | after a builtin memory-tool write | **notify only external providers** (skip builtin), mirror the write |
| `on_delegation(task, result)` | after a sub-agent completes | the parent Agent observes the delegation result |

### Memory Context Fence

```python
def build_memory_context_block(raw_context: str) -> str:
    # wrap with the <memory-context> tag to prevent the model from treating recalled content as user input
    return f"<memory-context>\n{sanitized}\n</memory-context>"
```

---

## 3. Plugin Layer: MemoryProvider ABC

File path: `agent/memory_provider.py` (232 lines)

### Abstract Interface

```python
class MemoryProvider(ABC):
    # Must implement
    @abstractmethod
    def name(self) -> str: ...              # "builtin", "honcho", "mem0"
    @abstractmethod
    def is_available(self) -> bool: ...     # fast check with no network call
    @abstractmethod
    def initialize(self, session_id, **kwargs): ...  # session initialization
    @abstractmethod
    def get_tool_schemas(self) -> List[Dict]: ...    # tools exposed to the LLM

    # Optional overrides (default no-op)
    def system_prompt_block(self) -> str: ...     # static text injected into the system prompt
    def prefetch(self, query) -> str: ...         # quick recall before each turn
    def queue_prefetch(self, query): ...          # background prefetch
    def sync_turn(self, user, assistant): ...     # persist a completed turn
    def handle_tool_call(self, name, args) -> str: ...  # handle a tool call
    def shutdown(self): ...                       # clean up resources
    def on_turn_start(self, turn_number, message): ...
    def on_session_end(self, messages): ...
    def on_pre_compress(self, messages) -> str: ...
    def on_memory_write(self, action, target, content): ...
    def on_delegation(self, task, result): ...
    def on_session_switch(self, new_session_id, parent_session_id, reset, **kw): ...  # v2026.4.23+
```

### `on_session_switch` — Mid-Session Session ID Switch Notification (v2026.4.23+)

Previously a provider received `session_id` only once, at initialization. But `session_id` gets **reassigned** in scenarios like `/resume`, `/branch`, `/reset`, `/new`, and context compression — the provider does not know, and subsequent writes land in the wrong session record.

`agent/memory_manager.py:on_session_switch()` now calls every provider's `on_session_switch(new_session_id, parent_session_id, reset, **kwargs)` when the session_id changes, letting the provider refresh its cached per-session state. The provider does not need to tear down and rebuild, only to update an internal handle. Errors are swallowed (logged at debug, not blocking the main flow).

### kwargs of initialize()

**Always provided**: `hermes_home` (the HERMES_HOME path), `platform` ("cli"/"telegram"/"discord"...)

**Possibly provided**: `agent_context` ("primary"/"subagent"/"cron"/"flush"), `agent_identity` (profile name), `agent_workspace` (shared workspace name), `parent_session_id` (a sub-agent's parent session), `user_id` (platform user ID)

### 8 Available Plugins

| Plugin          | Path                                           |
| ----------- | -------------------------------------------- |
| honcho      | `plugins/memory/honcho/` — Honcho AI dialectic user modeling |
| mem0        | `plugins/memory/mem0/`                       |
| hindsight   | `plugins/memory/hindsight/` — long-term memory + knowledge graph + entity resolution |
| holographic | `plugins/memory/holographic/`                |
| openviking  | `plugins/memory/openviking/`                 |
| retaindb    | `plugins/memory/retaindb/`                   |
| supermemory | `plugins/memory/supermemory/`                |
| byterover   | `plugins/memory/byterover/`                  |

Plugin discovery mechanism: scan the `plugins/memory/` directory, find subdirectories containing `__init__.py`, and call `is_available()` for a fast check.

### Hindsight Provider (v2026.5+ enhancement)

`plugins/memory/hindsight/__init__.py`: long-term memory with a knowledge graph, entity disambiguation, and multi-strategy retrieval. **Two modes: Cloud + Local.**

| Env Var | Default | Description |
|---------|------|------|
| `HINDSIGHT_API_KEY` | — | Cloud API key |
| `HINDSIGHT_BANK_ID` | `hermes` | memory bank id |
| `HINDSIGHT_BUDGET` | `mid` | recall budget: `low`/`mid`/`high` |
| `HINDSIGHT_API_URL` | `https://api.hindsight.vectorize.io` | API endpoint |
| `HINDSIGHT_MODE` | `cloud` | `cloud` / `local` |
| `HINDSIGHT_TIMEOUT` | 120s | API request timeout |
| `HINDSIGHT_IDLE_TIMEOUT` | 300s | local daemon idle shutdown (0 = never) |
| `HINDSIGHT_RETAIN_TAGS` | — | comma-separated retain tags |

Config fallback chain: `$HERMES_HOME/hindsight/config.json` (profile-scoped) → `~/.hindsight/config.json` (legacy shared).

**`update_mode='append'` probe** (`feat(hindsight): probe API for update_mode='append' support, dedupe across processes` / 3082fa0):

At startup, probe `<api_url>/version`, gated on Hindsight ≥ 0.5.0:
- **When supported**: stable session-scoped `document_id = session_id` + `update_mode='append'`, so cross-process retains for the same session merge into a single document (no more N process-stamped duplicates)
- **When unsupported**: `f"{session_id}-{start_ts}"` unique document_id (the resume-overwrite fix #6654 still applies)

`_append_capability_cache: Dict[str, bool]` caches the capability by API URL, probing once per process.

Plugin manifest hook: `on_session_end`.

---

## 4. Agent Integration Path

### Special Interception of the Memory Tool

The memory tool is **not in the tool registry**. It is intercepted explicitly in `run_agent.py`:

```python
# run_agent.py:6078-6100 — special branch, does not go through registry.dispatch()
elif function_name == "memory":
    result = memory_tool(
        action=args.get("action"),
        target=args.get("target", "memory"),
        content=args.get("content"),
        old_text=args.get("old_text"),
        store=self._memory_store,
    )
    # notify external providers to mirror the write
    if self._memory_manager and args.get("action") in ("add", "replace"):
        self._memory_manager.on_memory_write(action, target, content)
```

**Why not go through the registry?** Because the memory tool needs direct access to the `self._memory_store` instance, and the registry's handler signature does not pass the agent's internal state.

### Full Lifecycle

```text
session start
    │
    ├── MemoryStore.load_from_disk() → frozen snapshot
    ├── MemoryManager.add_provider(builtin)
    ├── MemoryManager.add_provider(honcho)  ← if configured
    ├── provider.initialize(session_id, hermes_home=..., platform=...)
    └── system prompt = builtin.system_prompt_block() + external.system_prompt_block()

each turn
    │
    ├── [before the API call]
    │   ├── prefetch_all(user_message) → merge all providers' recall
    │   └── wrap with the <memory-context> fence → inject into the current turn's user message
    │       (temporary injection, does not modify the original message, not persisted to the session)
    │
    ├── [tool call]
    │   ├── "memory" → special interception → MemoryStore.add/replace/remove
    │   │                        → on_memory_write() notifies external providers
    │   └── "honcho_*" etc. → MemoryManager.handle_tool_call() → route to the external provider
    │
    └── [after the API call]
        ├── sync_all(user_message, assistant_response) → persist to all providers
        └── queue_prefetch_all(user_message) → background-prefetch the next turn's context

before context compression
    │
    └── on_pre_compress(messages) → notify external providers to rescue information
        # ⚠️ flush_memories was completely removed in v2026.4.30 (refactor #15696) —
        # the equivalent responsibility is taken over by the background-review fork (auto-triggered every N turns).

session end
    │
    ├── on_session_end(messages) → hand the full history to providers
    └── shutdown_all() → clean up resources
```

### Background Memory Review

The system automatically triggers a background review every 10 turns (`_memory_nudge_interval`):

```python
# run_agent.py — turn counter
self._turns_since_memory += 1
if self._turns_since_memory >= 10:
    _should_review_memory = True  # trigger _spawn_background_review() after the main loop ends
```

The Review Agent examines the conversation history with `_MEMORY_REVIEW_PROMPT`, automatically calling the memory tool to extract persistent facts.

---

## 5. The Memory Tool the LLM Sees

```python
# tools/memory_tool.py:489-538 — tool schema
{
    "name": "memory",
    "description": "Save durable facts about the user or environment...",
    "parameters": {
        "action": "add | replace | remove",
        "target": "memory | user",
        "content": "the content to add/replace",
        "old_text": "the old text to match (required for replace/remove)"
    }
}
```

Guidance in the system prompt (`prompt_builder.py:144-156`):

```text
MEMORY_GUIDANCE:
- save user preferences, environment details, tool quirks, stable conventions
- prioritize information that "reduces the user's future corrections"
- do NOT save: task progress, session outcomes, completed-work logs, temporary TODOs
- found a new approach? save it with the skill tool, not memory
```

---

## 6. Configuration

```yaml
# config.yaml
memory:
  memory_enabled: true           # enable MEMORY.md (default false)
  user_profile_enabled: true     # enable USER.md (default false)
  memory_char_limit: 2200        # MEMORY.md char cap
  user_char_limit: 1375          # USER.md char cap
  nudge_interval: 10             # how many turns trigger a background memory review
  flush_min_turns: 6             # minimum turns before compression that allow a flush
  provider: honcho               # external provider name (optional)
```

---

## 7. Design Points

### Failure Isolation

In MemoryManager, every provider method call is inside a try/except. One provider crashing does not affect the others and does not block Agent execution.

### Mirroring Builtin Memory Writes

When the LLM calls `memory(action="add", target="user", content="user prefers dark mode")`:
1. MemoryStore writes `USER.md` (the local file)
2. `on_memory_write("add", "user", "user prefers dark mode")` notifies external providers
3. The external provider (e.g. Honcho) can sync this fact to its own backend

**Only add and replace trigger mirroring; remove does not.**

### Prefetch Caching

`prefetch_all()` is called once before each API call, with the result cached to `_ext_prefetch_cache`. Multiple tool calls within the same turn do not prefetch repeatedly (avoiding 10 tool calls = 10× latency).

---

## 8. FAQ

### Q1: Under a frozen snapshot, how does the current session see memory just written?

**Through the tool return value as a backstop.** After each `memory(action="add/replace/remove")` call, the return value contains **the full live set of entries**:

```json
{
  "success": true,
  "entries": ["entry1", "entry2", "the just-added entry3"],
  "usage": "65% — 1,430/2,200 chars",
  "entry_count": 3
}
```

The model can already see the latest content in the conversation context, with no need to update the system prompt.

```text
Turn 1:  system prompt contains the frozen snapshot [entry1, entry2]
Turn 3:  LLM calls memory(add, "entry3")
         → return value contains [entry1, entry2, entry3]  ← the model can see it
Turn 5:  LLM calls memory(replace, old="entry1", new="updated entry1")
         → return value contains [updated entry1, entry2, entry3]

system prompt always shows [entry1, entry2]  ← frozen, protecting the prefix cache
the conversation context holds the full live state  ← functionality unaffected
```

### Q2: What happens when the character limit is exceeded?

**Hard reject + return the current entries so the model manages space itself.** No automatic eviction, no LRU, no overflow.

```json
{
  "success": false,
  "error": "Memory at 2,100/2,200 chars. Adding this entry (200 chars) would exceed the limit. Replace or remove existing entries first.",
  "current_entries": ["entry1", "entry2", "entry3"],
  "usage": "2,100/2,200"
}
```

**Design intent**: Memory is not a database, it is a **carefully curated small index-card box**. Limiting space forces the model to curate — replace the stale, remove the unimportant, add the newly discovered.

### Q3: What about larger amounts of historical information?

Memory stores only **persistent facts** (2200 + 1375 chars). Larger amounts of historical information are retrieved via the **session_search tool**.

The two have a clear division of labor, with the system prompt explicitly guiding the model:

```text
MEMORY_GUIDANCE:
  "Do NOT save task progress, session outcomes, completed-work logs...
   use session_search to recall those from past transcripts."
```

---

## 9. Relationship to Session Search

Session Search is not part of Memory, but a **complementary mechanism** to the Memory system.

|          | Memory tool          | Session Search tool                        |
| -------- | ------------------ | ---------------------------------------- |
| **What it stores**  | persistent facts (preferences, environment, conventions)     | the full text of all historical conversations                                 |
| **Capacity**   | 2200 + 1375 chars (limited) | unlimited (SQLite, all sessions)                          |
| **Retrieval**  | no retrieval (injected directly into the system prompt)      | FTS5 keyword search + LLM summary                      |
| **Writer**  | the LLM actively calls the memory tool | automatic (each turn auto-persisted to SQLite)                    |
| **Read cost**  | zero (the frozen snapshot is in the system prompt)      | FTS5 query + Gemini Flash summary (one LLM call per session) |

### Session Search Workflow

```text
session_search(query="nginx config")
        │
  ┌─────▼──────┐
  │ FTS5 search │  BM25 ranking, take the top 50 matching messages
  └─────┬──────┘
        │
  group by session → dedup → exclude the current session → take top 3
        │
  ┌─────▼──────────────────┐
  │ LLM summary (parallel)  │  for each session, take ±50K chars around the match
  │ Gemini Flash, temp=0.1  │  produce a structured summary focused on the search terms
  └─────┬──────────────────┘
        │
  return per-session summaries (not the raw conversation text)
```

**Note**: Session Search is FTS5 keyword matching, not semantic vector search. Searching "nginx config" will not match a session that only wrote "reverse proxy". The search syntax supports `OR`, `NOT`, `"exact phrase"`, `prefix*`.

Two modes:
- **empty query** → list recent sessions (zero LLM cost, returning only title/preview/timestamp)
- **with query** → FTS5 search + parallel LLM summaries (up to 3-5 sessions)

## Related Pages

- [[memory-system-architecture]] — detailed API of the MemoryStore core class (this page)
- [[security-defense-system]] — security scanning of memory content
- [[skills-and-memory-interaction]] — the decision tree for skill–memory interaction
- [[context-compressor-architecture]] — `on_pre_compress` before compression (`flush_memories` was removed in v2026.4.30, replaced by the background-review fork)
- [[prompt-caching-optimization]] — how the frozen snapshot protects the prefix cache
- [[session-search-and-sessiondb]] — the Session Search tool (FTS5 + LLM summary)

## Related Files

- `tools/memory_tool.py` — the MemoryStore class + memory tool schema (including the 2026-05-26 `_sanitize_entries_for_snapshot()` line 174-208)
- `tools/threat_patterns.py` — **NEW 2026-05-26** the shared threat-pattern library (252 lines); `scan_for_threats(scope="strict")` is the shared entrypoint for memory load-time sanitization and write-time blocking
- `agent/memory_manager.py` — the MemoryManager orchestration layer (367 lines)
- `agent/memory_provider.py` — the MemoryProvider ABC interface (232 lines)
- `agent/builtin_memory_provider.py` — the builtin Provider (114 lines)
- `plugins/memory/` — 8 external Provider plugins
- `run_agent.py` — Agent integration (tool interception, prefetch, sync; the `flush_memories` tool has been deleted)
- `agent/prompt_builder.py` — the MEMORY_GUIDANCE system prompt
- `tools/session_search_tool.py` — the Session Search tool (FTS5 + LLM summary, 505 lines)
