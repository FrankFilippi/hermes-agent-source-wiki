---
title: Terminal Backends and the Environment Abstraction Layer
created: 2026-04-07
updated: 2026-05-31
type: concept
tags: [architecture, environments, terminal, isolation, cwd-persistence, spawn-via-env]
sources: [tools/environments/, tools/terminal_tool.py, tools/process_registry.py]
---

# Terminal Backends and the Environment Abstraction Layer

## Design Rationale

Hermes supports 7 terminal backends, providing different levels of isolation and persistence. The unified `terminal` tool abstraction lets the Agent switch seamlessly between backends.

## v0.14.0+ Performance Improvements

- **Adaptive subprocess poll (post-v0.14.0, PR #29006)**: The original `_run_bash` used a fixed poll interval to wait for the subprocess to exit, accumulating wasted time on long tails. After switching to adaptive polling, it **saves ~195ms on average per tool call**.
- **Termux TUI cold-start speedup (post-v0.14.0)**: Mobile hermes startup dropped from X seconds to Y seconds (see commit `c29b4f55d` for specifics).
- **Windows `creationflags` conflict fix (post-v0.14.0)**: `_run_bash` no longer throws when `windows_hide_flags` collides with existing kwargs by name (`hermes_cli/_subprocess_compat.py`).

## Backend Types

| Backend | Isolation level | Persistence | Use case |
|------|----------|--------|----------|
| **Local** | None | ✅ Local disk | Development, personal use |
| **Docker** | Container | ✅ Volume mounts | Testing, CI/CD |
| **SSH** | Remote host | ✅ Remote disk | Remote servers |
| **Modal** | Serverless | ✅ Snapshots | Cloud execution, on-demand startup |
| **Daytona** | Sandbox | ✅ Persistent sandbox | Secure execution |
| **Singularity** | Container | ✅ Volume mounts | HPC, scientific research |
| **Vercel Sandbox** | microVM | ✅ Snapshots (by task_id) | Cloud microVM, FileSyncManager credential/skill sync (v2026.4.23+) |

### Docker Containers Run as the Host User (v2026.4.23+)

`feat(docker): run container as host user` makes processes inside the container start with the host machine's UID/GID, avoiding the situation where files created by bind mounts end up owned by root and require sudo to clean up.

### docker_extra_args (2026-05-15)

`terminal.docker_extra_args` is an optional configuration item (disabled by default). The extra arguments within it are **appended verbatim** after the safe defaults of the `docker run` command, used to add capabilities not exposed by existing configuration keys (such as `--cap-add SETUID`). Non-string entries are logged and skipped. It can also be set via the `TERMINAL_DOCKER_EXTRA_ARGS='[...]'` environment variable.

## Terminal Tool

```python
# tools/terminal_tool.py

def terminal(
    command: str,
    background: bool = False,
    timeout: int = 180,
    workdir: str = None,
    pty: bool = False,
) -> dict:
    """Execute a terminal command"""
    
    # Resolve the backend type
    backend = os.getenv("TERMINAL_ENV", "local")
    
    # Dispatch to the corresponding backend
    if backend == "local":
        return _run_local(command, timeout, workdir)
    elif backend == "docker":
        return _run_docker(command, timeout, workdir)
    elif backend == "ssh":
        return _run_ssh(command, timeout, workdir)
    elif backend == "modal":
        return _run_modal(command, timeout, workdir)
    elif backend == "daytona":
        return _run_daytona(command, timeout, workdir)
    elif backend == "singularity":
        return _run_singularity(command, timeout, workdir)
```

## Unified Execution Model: Spawn-per-call

All 7 backends share the same execution model — **each command independently spawns a `bash -c` process**, maintaining environment consistency through a session snapshot:

```text
At initialization:
  login shell → capture session snapshot (env vars, functions, aliases)

On each command execution:
  spawn bash -c → source snapshot → execute command → capture CWD → exit
```

**BaseEnvironment** (`tools/environments/base.py`) defines the unified interface:

- `init_session()` — Launch a login shell once and capture the environment snapshot
- `_wrap_command(cmd)` — Inject the snapshot source + CWD-tracking markers
- `execute(cmd)` — Unified entry point: wrap → spawn → wait → return `{output, returncode}`
- `_run_bash(wrapped_cmd)` → Abstract method; each backend implements the specific process creation

**CWD persistence across calls** is implemented through output markers:
- Local backend: temporary file
- Remote backends (Docker/SSH/Modal): markers embedded in stdout

> Note: The old `PersistentShellMixin` (`persistent_shell.py`) was removed on 2026-04-09 and fully replaced by spawn-per-call + session snapshot.

## Environment Context

```python
# environments/tool_context.py

class ToolContext:
    """Tool execution context"""
    
    def __init__(self, environment: BaseEnvironment):
        self.environment = environment
        self.working_directory = "/root"
        self.env_vars = {}
    
    async def run_command(self, command: str, **kwargs) -> dict:
        return await self.environment.run_command(
            command,
            workdir=self.working_directory,
            env=self.env_vars,
            **kwargs
        )
```

## Unified File Sync (file_sync.py, 2026-04-10)

The SSH/Modal/Daytona backends use `tools/environments/file_sync.py` to sync files (credentials, skills, caches, etc.) between the local machine and the remote environment. Docker/Singularity use bind mounts and do not need it.

- **Change detection**: Based on mtime + file size, only changed files are uploaded
- **Deletion detection**: After a local file is deleted, the corresponding remote file is also cleaned up
- **Transactional rollback**: If either upload or deletion fails at any step, it rolls back to the previous state and retries next time
- **Rate limiting**: Syncs once every 5 seconds by default (`HERMES_FORCE_FILE_SYNC=1` forces a sync every time)

## Background Process Monitoring (watch_patterns, 2026-04-10)

The `terminal` tool added a `watch_patterns` parameter; when background process output matches the specified strings, the agent is notified in real time:

```python
terminal(command="pytest -v", background=True, watch_patterns=["ERROR", "FAIL", "listening on port"])
```

| Parameter | Value |
|------|-----|
| Matching method | Substring match (not regex) |
| Rate limiting | At most 8 notifications per 10-second window |
| Overload protection | Automatically disabled after 45 seconds of sustained overload |
| Output truncation | At most 20 lines, 2000 characters |

Notifications are passed to the CLI/Gateway main loop via `ProcessRegistry.completion_queue`, triggering an automatic agent response.

### `background=true` Silent-run Warning (2026-05-23, `d97c324`, #31289)

`tools/terminal_tool.py:1962-1990`: When `background=true` is set with neither `notify_on_complete=true` **nor** `watch_patterns`, the tool result embeds a `hint` field telling the agent: "this process runs SILENTLY".

```text
background=true without notify_on_complete=true means this process runs
SILENTLY — you will not be told when it exits. If this is a bounded task
(test suite, build, CI poller, deploy, anything with a defined end), you
almost certainly wanted notify_on_complete=true so the system pings you
on exit. Re-launch with notify_on_complete=true, or call
process(action='poll') / process(action='wait') yourself to learn the
outcome. Only ignore this hint for genuine long-lived processes that
never exit (servers, watchers, daemons).
```

Background: The 2026-05 PR #31231 incident — a bg CI poller finished, the agent did not notice, and the user manually surfaced the result. This hint is a necessary reminder for bounded tasks (a false negative is worse than a false positive); for servers/watchers it is a false positive and the agent should ignore it.

## Windows Process Tree Termination (2026-05-23, `7ce6b50`)

`tools/process_registry.py:436-475 _terminate_host_pid` — the Windows branch now uses `taskkill /PID <pid> /T /F` (previously `os.kill(pid, SIGTERM)` → `TerminateProcess`, which **only** killed the target handle, leaving Chromium renderer / GPU / network helper child processes orphaned). The POSIX branch, and the fallback when `taskkill.exe` is missing, fall back to the `os.kill` chain.

Companion change (`22f3f5a`): `tools/browser_tool.py:9` browser daemon cleanup now uses `ProcessRegistry._terminate_host_pid()` (psutil leaf-to-root traversal), no longer orphaning Chromium child processes.

## Superiority Analysis

### Comparison with Other Agent Frameworks

| Feature | Hermes | Cursor | Claude Code |
|------|--------|--------|-------------|
| Number of backends | ✅ 7 | ❌ 1 | ❌ 1 |
| Serverless support | ✅ Modal | ❌ | ❌ |
| Sandbox isolation | ✅ Daytona | ❌ | ❌ |
| HPC support | ✅ Singularity | ❌ | ❌ |
| Session Snapshot | ✅ | ❌ | ❌ |
| Environment snapshot | ✅ Modal | ❌ | ❌ |

## Configuration File

```yaml
# ~/.hermes/config.yaml
terminal:
  backend: "local"  # local/docker/ssh/modal/daytona/singularity/vercel_sandbox
  
  docker:
    image: "ubuntu:22.04"
    volumes: ["~/work:/root/work"]
  
  ssh:
    host: "remote-server"
    user: "ubuntu"
    key_path: "~/.ssh/id_rsa"
  
  modal:
    app_name: "hermes-agent"
    image: "python:3.11"
  
  daytona:
    api_key: "${DAYTONA_API_KEY}"
    image: "ubuntu:22.04"
```

## Lazy-Install Terminal Backends (v0.14.0+)

`tools/lazy_deps.py` (613 lines) lists entries such as `terminal.modal` / `terminal.daytona` / `terminal.vercel`: the SDK is installed **only on first use**. `pip install hermes-agent` by default ships only local + docker + singularity; cloud backends are lazy-installed on demand. The `[all]` extras in `pyproject.toml:174-207` correspondingly drop these dependencies now covered by lazy loading.

Effects:
- **Lighter install** — users who don't use cloud terminals don't download the Modal/Daytona/Vercel SDKs
- **Smaller transitive vulnerability surface** — the attack surface expands with actual usage rather than being fully exposed all at once

## Related Pages

- [[credential-pool-and-isolation]] — Credential pool and environment isolation (terminal backend environments)
- [[multi-agent-architecture]] — Sub-agents use independent terminal backends for execution
- [[tool-registry-architecture]] — The terminal tool is registered via the registry

## 2026-05-31 Increment — cwd persistence + spawn_via_env double-wrapping prevention

### 1. Terminal cwd Persistence (`7a315bd70`)

`fix(tools): preserve live session cwd in terminal_tool, and keep ACP update_cwd authoritative`:

**Problem**: `terminal_tool` **forcibly** re-sent the init-time / config cwd on every command, overwriting the accumulated within-session `cd` state. The environment side's `env.cwd` had already been updated to the new directory, but every foreground / background call stomped it back to the old value.

**Fix**: `tools/terminal_tool.py:1738 _resolve_command_cwd(env, explicit_cwd, init_cwd)` adds a resolver with the following priority:

1. **ACP-explicit `update_cwd`** (highest priority; when the ACP protocol explicitly tells the cwd, it cannot be overwritten by other sources)
2. **live `env.cwd`** (session-accumulated state, including the result of the agent's own `cd ...`)
3. **`init_cwd`** / config cwd (fallback)

Call sites:

- `tools/terminal_tool.py:2034` foreground execute
- `tools/terminal_tool.py:2255` background spawn (`cwd` field of `process_registry.spawn_via_env(...)`)

### 2. spawn_via_env Prevention of Double compound-rewrite Wrapping (`6f8975dcd`)

`fix(tools): don't compound-rewrite spawn_via_env background wrappers`:

**Problem**:

- Background tasks on non-local backends (SSH / Docker / Modal / Daytona / Singularity) go through `tools/process_registry.py:651 spawn_via_env`, which builds a **hand-crafted shell-safe wrapper** (already containing `nohup` / `&` / `disown` / output redirection / `setsid` adapted to the backend).
- The `tools/environments/base.py:843` execute path by default still passes through `_rewrite_compound_background` (to guard against the `A && B &` subshell-wait trap), treating the already-constructed wrapper as a **bare user command and rewriting it a second time** — breaking the correct semantics (e.g., `nohup` no longer detaches, `disown` fails).

**Fix** (`tools/environments/base.py:843-846`):

```python
# Some callers (spawn_via_env) already produce shell-safe wrappers and
# pass rewrite_compound_background=False.
if rewrite_compound_background:
    from tools.terminal_tool import _rewrite_compound_background
    exec_command = _rewrite_compound_background(exec_command)
```

When `spawn_via_env` calls execute, it passes `rewrite_compound_background=False`, skipping the second rewrite.

---

## Related Files

- `tools/terminal_tool.py` — Terminal tool
- `tools/environments/` — 7 backend implementations (including vercel_sandbox.py)
- `tools/lazy_deps.py` — Lazy install manifest (v0.14.0+, lines 77-173 include terminal.modal/daytona/vercel)
- `environments/tool_context.py` — Tool execution context
