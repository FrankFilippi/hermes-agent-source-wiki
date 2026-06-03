---
title: Kanban Multi-Agent Board
created: 2026-05-22
updated: 2026-05-31
type: concept
tags: [kanban, multi-agent, delegation, durable, sqlite, dispatcher, worker, attachments, goal-mode]
sources: [plugins/kanban/, hermes_cli/kanban.py, hermes_cli/kanban_db.py, hermes_cli/kanban_decompose.py, hermes_cli/kanban_swarm.py, hermes_cli/kanban_diagnostics.py, tools/kanban_tools.py, gateway/run.py]
---

# Kanban Multi-Agent Board

> **2026-05-31 increment (hermes-agent `eb3cf9750`) — two new features + three reliability fixes**:
>
> ### File attachments (#35395, `b47cb1bbf`)
>
> Tasks can directly attach PDFs / images / source documents, which the worker reads via `read_file` / `pdftotext` — no longer requiring source-material paths to be pasted into the task body.
>
> **Data layer** (`hermes_cli/kanban_db.py`):
>
> - `:889 class Attachment` dataclass
> - `:1044-1079 CREATE TABLE task_attachments` (additive migration) + `idx_attachments_task(task_id, created_at)` index
> - `:399 attachments_root(board)` + `:429 task_attachments_dir(task_id, board)` path helpers; overridable via `HERMES_KANBAN_ATTACHMENTS_ROOT`
> - `:2535 add_attachment(...)` INSERT + `:2557 list_attachments` + `:2577 get_attachment`
>
> **Dashboard API** (`plugins/kanban/dashboard/plugin_api.py`):
>
> - `:638-640 _MAX_ATTACHMENT_BYTES = 25 * 1024 * 1024` (25 MB single-upload cap)
> - `:687-727` POST multipart upload, rejected when over the cap
> - `:763 root.resolve()` containment check, traversal-safe filenames
>
> **Worker context**: `build_worker_context` injects each attachment's **absolute path** into the worker system prompt; the worker reads it via the full file/terminal tools.
>
> **Tests**: 13 cases (DB accessor, REST round-trip, traversal protection, download path root-containment).
>
> ### goal_mode cards (#35710, `0cd7d54b0`)
>
> A card can declare `goal_mode=true`, and the dispatched worker is automatically wrapped in a Ralph-style `/goal` loop: each round, an auxiliary LLM judge checks against the card title+body, and if not complete continues within the **same session** until (a) the judge passes / (b) the worker itself calls `complete_task` / (c) the round budget is exhausted → **block the card for human review** (never silently exits).
>
> **Schema** (`hermes_cli/kanban_db.py`):
>
> - `:737 goal_mode: bool = False` + `:740 goal_max_turns: Optional[int] = None` (Task fields)
> - `:974 goal_mode INTEGER NOT NULL DEFAULT 0` + `:977 goal_max_turns INTEGER` (CREATE TABLE)
> - `:1616-1624` additive migration: old DBs automatically ADD COLUMN
> - `:813-817` row → Task deserialization (NULL fields in old DBs fall back to false / None)
>
> **External interface**:
>
> - `tools/kanban_tools.py` `kanban_create` tool gains `goal_mode` / `goal_max_turns` parameters (the orchestrator can choose the mode per card during fan-out)
> - Kanban CLI: `hermes kanban create --goal` / `--goal-max-turns N`
>
> Shares the judgment logic (same judge schema) with [[goal-and-ralph-loop]].
>
> ### Reliability triple
>
> - **`c70dca3a8` `fix(kanban): rebuild legacy TEXT-PK tables to INTEGER AUTOINCREMENT on open`** — a pre-AUTOINCREMENT schema DB caused `int(None)` on a NULL id, crashing the gateway notifier on every tick. On open, **rebuild** to INTEGER PRIMARY KEY AUTOINCREMENT, preserving data.
> - **`6ab71d3bb` `fix(kanban): prevent infinite retry loop when worker exhausts iteration budget`** — `recompute_ready()` no longer resets `consecutive_failures` to 0 during auto-recover, letting the circuit-breaker take effect correctly and preventing infinite retries after the iteration budget is exhausted.
> - **`8e5a6854c` `fix(kanban): align recompute_ready guard with breaker's configured failure_limit`** — the guard threshold is aligned with the breaker's configured `failure_limit` (previously a hard-coded constant, decoupled from config).
> - **`10dec7c6d` `fix(kanban): respect mobile safe areas in task detail drawer` (#35378)** — the Dashboard mobile task-detail drawer avoids the notch / home indicator.
>
> ---
>
> **2026-05-23 update**: added the `hermes kanban promote <id> [--ids id...]` subcommand for manual todo→ready recovery (see § CLI command overview).
>
> **2026-05-29 update (hermes-agent `689ef5e2`) — reliability wave**:
>
> - **`POST /api/plugins/kanban/runs/{run_id}/terminate`** endpoint (commit `9d4fda995`) — `plugins/kanban/dashboard/plugin_api.py:1317-1318` (`@router.post("/runs/{run_id}/terminate")` → `terminate_run_endpoint(...)`), tests `tests/plugins/test_kanban_worker_runs.py:306-425`
> - **per-profile concurrency cap + `default_assignee` fallback** (`3b6347af1`, #34244, #27145, #21582)
> - **CLI dispatch respects config's `max_in_progress`/`max_spawn`** (`69b74c15a`, #34337)
> - **SQLite tear-resistant writes**: `secure_delete` + `cell_size_check` + `synchronous=FULL` (`6416dd518`)
> - **zombie reaper lifted out of `dispatch_once`** + crashed-worker grace-period detection (`ffdc937c1` / `c002668ff`)
> - **blocked / iteration-exhausted three-gap fix** (`592a4ffb6`, #29747)
> - **worker SIGTERM must terminate the process** (`f30db14ce`, #28181)
> - **worker runtime activity bridged to the board heartbeat** (`bc31ee5cf`, #31752)
> - **Windows init lock guard + sqlite concurrency hardening** (`3ba896273` / `90b6b3d18`)
> - **close kanban.db FD after every connect()** (`ebe04c66c`)
> - **corrupt-DB backup filename changed to content-addressed** (`6f9182cb3`)
> - **`unblock` gains `--reason` flag, symmetric with `block`** (`ae6817f7f`, #30897)
> - **STATUS_DEAD for terminal OAuth failures** (credential-pool side, `86a389fee`, #32849)
>
> See [[2026-05-29-update#7-kanban-可靠性-wave]] for details.

## Overview

Kanban is the **durable multi-agent collaboration board** that Hermes introduced in v0.13 (v2026.5.7). Unlike the 4 in-process mechanisms in [[multi-agent-architecture]] (delegate_task / MoA / Background Review / send_message), Kanban is a **cross-Session, cross-Profile, cross-process** coordination primitive:

- Tasks live in SQLite and survive restarts
- Multiple Hermes workers run concurrently, claiming atomically via WAL + CAS
- A dispatcher embedded in the Gateway ticks once every 60s, dispatching tasks automatically
- A full reliability stack: heartbeat / claim TTL / zombie-process detection / failure circuit-breaking / hallucination interception

In short: it extends "one agent doing one thing" into "**a project board an AI team can actually run to completion**".

Source locations:

- `hermes_cli/kanban_db.py` — data model + scheduling core
- `hermes_cli/kanban.py` — `hermes kanban *` CLI
- `hermes_cli/kanban_decompose.py` / `kanban_specify.py` — LLM-driven task decomposition
- `hermes_cli/kanban_swarm.py` — topology helpers
- `tools/kanban_tools.py` — MCP tools
- `plugins/kanban/dashboard/plugin_api.py` — Dashboard backend
- `gateway/run.py` — embedded dispatcher tick

---

## Data Model

### Task (`kanban_db.py:600-729`)

| Field | Description |
|------|------|
| `id` | Task ID in the form `t_<hex>` |
| `status` | 9 states: triage / todo / scheduled / ready / running / blocked / review / done / archived |
| `assignee` | Executing Profile name (i.e. which hermes profile runs it) |
| `priority` | Scheduling priority |
| `workspace_kind` | scratch / worktree / dir |
| `workspace_path` | Explicit path (worktree/dir mode) |
| `claim_lock` | UUID; the worker holding this lock runs exclusively |
| `claim_expires` | unix ts; the dispatcher reclaims on timeout |
| `consecutive_failures` | Failure count; auto-block when it reaches `max_retries` |
| `worker_pid` | PID of the spawned worker (for liveness detection) |
| `last_heartbeat_at` | Worker self-reported heartbeat time |
| `current_run_id` | Points to the current active row in `task_runs` |
| `skills` | JSON array; forces these skills to load into the worker |
| `max_retries` | per-task circuit-breaker threshold |
| `session_id` | Originating chat / agent session id |

### Run (`kanban_db.py:731-782`)

Each execution of a Task produces a `task_runs` row, recording profile, outcome (success/failed/crashed/timed_out/gave_up), summary, metadata, error, and start/end times. **Structured handoff** is passed to downstream tasks via `summary` + `metadata` (JSON).

### Board (`kanban_db.py:396-472`)

Multi-board support; each board has its own independent SQLite.

- Default board: `~/.hermes/kanban.db`
- Other boards: `~/.hermes/kanban/boards/<slug>/kanban.db`
- workspace directory: `~/.hermes/kanban/workspaces/<task_id>/`
- worker log: `~/.hermes/kanban/logs/<task_id>.log`
- current board pointer: `~/.hermes/kanban/current` (single-line text file)

### Table Schema (`kanban_db.py:808-966`)

- `tasks` — main board rows
- `task_links` — parent-child dependency edges (`parent_id`, `child_id`)
- `task_comments` — audit comments
- `task_events` — append-only event stream (status changes, completion, crash, heartbeat)
- `task_runs` — history of each attempt

**Concurrency strategy** (`kanban_db.py:61-68`): WAL mode + `BEGIN IMMEDIATE` write serialization, CAS guaranteeing at most one claimer.

---

## State Machine

```
triage ──[decompose/specify]──> todo
todo ─────[dependencies satisfied]──────> ready
ready ────[dispatcher claim]──> running
running ──[complete / block]──> done | blocked
blocked ──[manual unblock]────> ready
scheduled ─[manual/cron]────> ready
review ───[reviewer done]──> done | running
done ─────[archive]──> archived
```

- `todo → ready`: the dispatcher's `recompute_ready()` auto-promotes after checking that all parents are done
- `ready → running`: the dispatcher claims atomically via CAS (`status='ready' AND claim_lock IS NULL`)
- `running → blocked`: a worker or human marks it stuck; requires manual unblock
- `scheduled`: a time-wait state (v1 relies on manual/cron to bump it to ready; auto-promote possible in future)

---

## Worker Lifecycle

### Claim (`kanban_db.py:claim_task` @ 2156)

```python
def claim_task(conn, task_id, ttl_seconds=None):
    """Atomically transition ready → running, creating a task_runs row."""
```

- CAS: `status='ready' AND claim_lock IS NULL`
- Returns a Run object containing `claim_lock` (UUID) + `claim_expires` (now + TTL)
- TTL defaults to `DEFAULT_CLAIM_TTL_SECONDS = 15 * 60` (`kanban_db.py:109`), overridable via `HERMES_KANBAN_CLAIM_TTL_SECONDS`

### Dispatch tick (`kanban_db.py:dispatch_once` @ 4702)

Every 60s (`kanban.dispatch_interval_seconds`):

1. `os.waitpid(-1, os.WNOHANG)` reaps zombie child processes
2. **Release expired claims**: tasks with `claim_expires < now` return to ready
3. **Detect stuck running**: when `now - last_heartbeat_at > dispatch_stale_timeout_seconds`, reclaim (0 = disabled)
4. **Detect crashed workers**: `os.kill(pid, 0)` throws → the process is dead; reclaim + increment `consecutive_failures`, and auto-block when it exceeds `max_retries` (`detect_crashed_workers` @ 4223)
5. **Promote ready**: `recompute_ready()` @ 2096 transitions todo tasks whose parents are all done to ready
6. **Dispatch workers**: for ready+assignee+no-claim tasks, atomically claim + call `_default_spawn` @ 5267

### Default spawn

```bash
hermes -p <assignee> --board <board> kanban-worker <task_id>
```

env:

- `HERMES_KANBAN_TASK=<task_id>`
- `HERMES_KANBAN_RUN_ID=<run_id>`
- `HERMES_KANBAN_BOARD=<board>`

### Heartbeat (`kanban_db.py:heartbeat_worker` @ 3906)

The worker actively calls `hermes kanban heartbeat <task_id> [--note ...]` or the MCP `kanban_heartbeat`:

- Updates `task.last_heartbeat_at`
- Appends a `heartbeat` event
- Implicitly extends the claim TTL

### Reclaim (`kanban_db.py:reclaim_task` @ 2489)

Manually or automatically releases a running task's claim:

- Appends a reclaim event + reason
- Returns to ready (or to todo if dependencies are not satisfied)

### Zombie detection (`kanban_db.py:detect_crashed_workers` @ 4223)

```python
def detect_crashed_workers(conn):
    """Find tasks with status='running' AND worker_pid IS NOT NULL but whose process has died."""
```

- Query all `running` tasks
- `os.kill(pid, 0)`, throwing ProcessLookupError → the process is dead
- Call `_record_worker_exit` @ 3728 (Windows uses Popen GC)
- Auto-block if `consecutive_failures >= max_retries`

### Circuit-breaking (`kanban_db.py` `_record_task_failure`)

Three classes of failure share `consecutive_failures`:

- spawn failure
- timeout (worker exceeds `max_runtime_seconds`)
- crash (PID disappears)

Thresholds:

- per-task: `hermes kanban create --max-retries N`
- per-board: `kanban.failure_limit` (default 3)

**Only successful completion resets it to zero.**

### Hallucination interception (`kanban_db.py:complete_task` @ 2721)

```python
def complete_task(conn, task_id, result=None, summary=None, metadata=None):
```

- Scans `summary` + `created_cards` for `t_<hex>` references
- Queries the database to verify existence
- **Existence failure → refuse completion**, appends a `completion_blocked_hallucination` event
- When a reference is dubious but completion can still proceed, appends a `suspected_hallucinated_references` warning

The Dashboard diagnostics widget surfaces these events + recovery actions.

---

## Task Orchestration

### Dependencies (`task_links` table + `recompute_ready()`)

```sql
CREATE TABLE task_links (parent_id TEXT, child_id TEXT, PRIMARY KEY ...)
```

Each tick the dispatcher queries all `status='todo'`, verifies that all parents in `task_links` are `done`, and promotes to ready when all are satisfied.

### Respawn guard (`kanban_db.py:check_respawn_guard` @ 4576)

Prevents deterministic blockers (quota exhaustion, auth failure) from thrashing:

```python
def check_respawn_guard(conn, task_id):
    """Check whether the last failure error is a deterministic blocker; if so, defer dispatch."""
```

After matching auth / quota keywords, returns a defer reason and the dispatcher skips that tick.

### Auto-decompose (`kanban_decompose.py`)

Read the triage-column task → auxiliary LLM (with profile roster) → JSON `{fanout: bool, tasks: [{title, body, assignee, parents: [indices]}]}` → atomically create subtasks + links → root triage → todo.

When fanout is not appropriate, degrade to `kanban_specify` (single-task promotion).

### Swarm topology (`kanban_swarm.py:77`)

```
root (immediately done, serves as shared blackboard)
├─ worker_1 (ready)
├─ worker_2 (ready)
└─ verifier (todo, depends on all workers)
   └─ synthesizer (todo, depends on verifier)
```

- root marked done can still receive comments (shared blackboard)
- workers read each other's sibling summaries
- verifier + synthesizer read all worker outputs + comments
- structured handoff goes through JSON comments on root

---

## CLI Command Overview

Full commands via `hermes kanban --help`. Main ones:

### Board management
- `hermes kanban boards list/create <slug>/switch <slug>`

### Task lifecycle
- `hermes kanban create <title> [--body ...] [--assignee <profile>] [--max-retries N] [--skills s1,s2]`
- `hermes kanban list [--mine] [--status s] [--assignee p]`
- `hermes kanban show <id>` — details + events + comments
- `hermes kanban complete/block/unblock/archive <id>`
- `hermes kanban promote <task_id> [reason ...] [--ids id1 id2 ...] [--force] [--dry-run] [--json]` — **manual todo→ready recovery path** (2026-05-23, `d46adad`/`b207dc2`), used for parent-done transitions missed by the auto-promote daemon (issue #28822); `--ids` for batch; writes `task_events` `kind="promoted_manual"` to distinguish from the daemon's automatic `kind="promoted"`, so audit consumers can filter human actions; `--force` promotes even when parent dependencies are not done. Source: `hermes_cli/kanban.py:553-584` + `hermes_cli/kanban_db.py:+71` new method `promote_task()`

### Claim + dispatch
- `hermes kanban claim <id> [--ttl 900]`
- `hermes kanban reclaim <id> [--reason ...]`
- `hermes kanban dispatch [--dry-run] [--max 10]` — run one tick

### Worker signals
- `hermes kanban heartbeat <id> [--note ...]`
- `hermes kanban comment <id> <text...>`

### Dependencies
- `hermes kanban link <parent> <child>` / `unlink <parent> <child>`

### Triage promotion
- `hermes kanban specify <id>`
- `hermes kanban decompose <id> [--all]`

### Observation
- `hermes kanban diagnostics [--severity warning|error|critical]`
- `hermes kanban stats`
- `hermes kanban watch [--assignee ...]`
- `hermes kanban runs <id>`
- `hermes kanban log <id> [--tail N]`

---

## MCP Tools (`tools/kanban_tools.py`)

Registration condition: inside a worker (`HERMES_KANBAN_TASK` env set) or a profile enabling the `kanban` toolset (orchestrator).

### Worker tools (can only modify their own task_id)
- `kanban_complete(task_id, result, summary, metadata)`
- `kanban_block(task_id, reason)`
- `kanban_heartbeat(task_id, note)`
- `kanban_comment(task_id, text, author)`

### Orchestrator tools
- `kanban_create(title, body, assignee, ...)`
- `kanban_list(assignee, status, ...)` — max 50-200
- `kanban_unblock(task_ids)`
- `kanban_show(task_id)`

---

## Dashboard Integration

Backend (`plugins/kanban/dashboard/plugin_api.py`):

| Endpoint | Purpose |
|------|------|
| `GET /api/plugins/kanban/board` | Whole board grouped by status |
| `GET /api/plugins/kanban/tasks/<id>` | Drawer view |
| `POST /api/plugins/kanban/tasks` | Create |
| `PATCH /api/plugins/kanban/tasks/<id>` | Change status/assignee/priority |
| `POST /api/plugins/kanban/tasks/<id>/reclaim` | Release claim |
| `POST /api/plugins/kanban/tasks/<id>/reassign` | Change assignee |
| `POST /api/plugins/kanban/tasks/<id>/specify` | aux LLM promotion |
| `GET /api/plugins/kanban/diagnostics` | Anomaly signals |
| `GET /api/plugins/kanban/workers/active` | Currently running workers |
| `GET /api/plugins/kanban/runs/<id>/inspect` | psutil process stats |

Frontend: board drag-and-drop + drawer + recovery popover + WebSocket event stream.

---

## Multi-Board Support

Each board is independent: DB + workspace + log, fully isolated. `hermes kanban boards switch <slug>` writes `~/.hermes/kanban/current`. Each tick the dispatcher enumerates all boards and runs `dispatch_once` independently (`gateway/run.py:5204-5219`). A newly created board is automatically picked up on the next tick.

---

## Configuration

### config.yaml

```yaml
kanban:
  dispatch_in_gateway: true       # gateway runs the dispatcher (default true)
  dispatch_interval_seconds: 60   # tick interval
  max_spawn: null                 # concurrent spawn cap (null = unlimited)
  max_in_progress: null           # simultaneous running cap
  failure_limit: 3                # circuit-breaker threshold
  dispatch_stale_timeout_seconds: 0  # 0 = disable stale detection

auxiliary:
  triage_specifier: {...}         # aux LLM for specify
  kanban_decomposer: {...}        # aux LLM for decompose

dashboard:
  kanban:
    default_tenant: ""
    lane_by_profile: true
    include_archived_by_default: false
    render_markdown: true
```

### Environment Variables

| Variable | Purpose |
|------|------|
| `HERMES_KANBAN_DISPATCH_IN_GATEWAY` | falsy → disable the gateway dispatcher |
| `HERMES_KANBAN_BOARD` | fix the current board |
| `HERMES_KANBAN_DB` | explicit DB path (highest priority) |
| `HERMES_KANBAN_WORKSPACES_ROOT` | explicit workspace root |
| `HERMES_KANBAN_CLAIM_TTL_SECONDS` | override the default 900s |
| `HERMES_KANBAN_TASK` | task ID for the worker process |
| `HERMES_KANBAN_RUN_ID` | run ID for the worker process |

---

## Relationship to [[multi-agent-architecture]]

Kanban is the **5th mechanism** of the Hermes multi-agent system, distinct from the in-process delegate_task / MoA / Background Review / send_message:

| Dimension | in-process | Kanban |
|------|-----------|--------|
| Lifetime scope | single session | cross session / restart |
| Coordination granularity | single parent → subtask | arbitrary DAG |
| Persistence | none (IPC + memory) | SQLite WAL |
| Failure recovery | parent retry | heartbeat + reclaim + circuit-breaking |
| Profile isolation | single profile | cross-profile, independent per task |
| User interface | tool call | CLI + Dashboard + MCP |

Use cases: long-running iterative work (refactoring, research), human-AI collaboration (humans set priorities, AI runs implementation), multi-Profile workflow distribution.

---

## DB Corruption Hardening (2026-05-23, PR #30858 + #30862)

After v0.14.0, the user community saw "kanban.db mysteriously corrupted → auto-rebuilt and overwrote old tasks" incidents, root-caused to [[interrupt-and-fault-tolerance|TLS FD recycling]] writing a 24-byte TLS application-data record over the SQLite header. This wave adds **DB-side fail-closed** handling:

### `_guard_existing_db_is_healthy` + `KanbanDbCorruptError` (`kanban_db.py:1010-1132`)

```
connect(path)                              # kanban_db.py:1135
  └─ _guard_existing_db_is_healthy(path)   # :1077-1132
       ├─ resolve() + size>0 check
       ├─ sqlite3.connect(...) PRAGMA integrity_check
       ├─ ok        → _INITIALIZED_PATHS cache
       ├─ corrupt   → _backup_corrupt_db(path) + raise KanbanDbCorruptError
       └─ Locked    → let sqlite3.OperationalError propagate (not treated as corrupt)
```

- **Fail-closed**: integrity_check not `"ok"` → directly raise `KanbanDbCorruptError` (`:1010-1026`); the caller cannot silently rebuild the schema.
- **Preserve evidence**: the corrupt DB is copied to `<db>.corrupt.<YYYYMMDD_HHMMSS>.bak`, with WAL/SHM sidecars backed up together (`:1029-1074`).
- **Cache-friendly**: after the probe succeeds, the path enters `_INITIALIZED_PATHS`, and subsequent `connect()` in the same process skips re-checking (`:1113`).
- **No false positive on lock contention**: `sqlite3.OperationalError` is directly `raise`d, avoiding mistaken backup of a DB undergoing a WAL checkpoint (`:1124-1126`).

### Backup Path CodeQL Hardening (`c4b8f5e`)

All writes in `_backup_corrupt_db` happen within `path.resolve().parent`; after constructing each `candidate = parent / basename_only`, it asserts `candidate.parent != parent → return None` (`kanban_db.py:1051-1052, 1057-1058, 1069-1070`). The WAL/SHM sidecars also go through the resolved-parent path, with `..` segments collapsed before any I/O. Functionally equivalent, this merely gives the static analyzer a containment proof. 163/163 tests pass.

## Scratch Workspace One-Time Visibility (2026-05-23, PR #30949)

`hermes_cli/kanban_db.py:3109-3181`: the user community reported "progress files vanished, no warning anywhere"; this commit upgrades "scratch = ephemeral by design" into "by design **and visible**".

The first time a scratch workspace is created on this install:

1. A one-time warning log: "scratch workspaces are ephemeral — they're deleted when the task completes." (`:3117-3121`)
2. Appends a `tip_scratch_workspace` event on the task (`:3174`) — visible to `task_events` consumers such as the Dashboard
3. Touches a sentinel `~/.hermes/kanban/.scratch_tip_shown` (`:3141-3181`), keeping subsequent creations silent install-wide

The behavior is unchanged — scratch is still ephemeral; it merely makes the contract explicit. The docs (en + ko) also add "Deleted when the task completes" / "Preserved on completion".

---

## File / Function Index

| Function | Location |
|------|------|
| Data model (Task / Run / Board) | `kanban_db.py` Task / Run / Board dataclass |
| Schema (5 tables) | `CREATE TABLE` in `kanban_db.py` |
| `DEFAULT_CLAIM_TTL_SECONDS` | `kanban_db.py:109` (900s) |
| `claim_task` | `kanban_db.py:2156` |
| `reclaim_task` | `kanban_db.py:2489` |
| `complete_task` + hallucination interception | `kanban_db.py:2721` |
| `heartbeat_worker` | `kanban_db.py:3906` |
| `_record_worker_exit` | `kanban_db.py:3728` |
| `detect_crashed_workers` | `kanban_db.py:4223` |
| `check_respawn_guard` | `kanban_db.py:4576` |
| `dispatch_once` | `kanban_db.py:4702` |
| `recompute_ready` | `kanban_db.py:2096` |
| `_default_spawn` | `kanban_db.py:5267` |
| Decompose | `hermes_cli/kanban_decompose.py` |
| Specify | `hermes_cli/kanban_specify.py` |
| Swarm topology | `hermes_cli/kanban_swarm.py:77` |
| Diagnostics rules | `hermes_cli/kanban_diagnostics.py` |
| CLI subcommands | `hermes_cli/kanban.py:191+` |
| MCP tools | `tools/kanban_tools.py:49-90` |
| Dashboard API | `plugins/kanban/dashboard/plugin_api.py` |
| Gateway dispatcher | `gateway/run.py:4996-5219` |
| `KanbanDbCorruptError` + `_guard_existing_db_is_healthy` | `kanban_db.py:1010-1132` (2026-05-23+) |
| `_backup_corrupt_db` (CodeQL hardening) | `kanban_db.py:1029-1074` |
| Scratch tip + sentinel | `kanban_db.py:3109-3181` (2026-05-23+) |
| **Attachment dataclass + table** | `kanban_db.py:889` (dataclass) + `:1044-1079` (schema) + `:2505-2620` (accessors, 2026-05-30 #35395) |
| **`attachments_root` / `task_attachments_dir`** | `kanban_db.py:399` / `:429` (`HERMES_KANBAN_ATTACHMENTS_ROOT` overridable) |
| **Attachment Dashboard API** | `plugins/kanban/dashboard/plugin_api.py:638-727` (POST/GET/DELETE, 25 MB cap, containment) |
| **`goal_mode` / `goal_max_turns` fields** | `kanban_db.py:737,740` (Task) + `:974,977` (CREATE TABLE) + `:1616-1624` (additive migration) |

---

*Last verified: 2026-05-31, HEAD `eb3cf9750` (Kanban attachments + goal_mode + legacy schema rebuild verified in source).*
