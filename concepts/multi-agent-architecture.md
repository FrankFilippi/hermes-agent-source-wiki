---
title: Hermes Multi-Agent Architecture
created: 2026-04-08
updated: 2026-05-22
type: concept
tags: [architecture, module, agent, delegation, concurrency, kanban]
sources: [tools/delegate_tool.py, tools/mixture_of_agents_tool.py, run_agent.py, hermes_cli/kanban_db.py, plugins/kanban/]
---

# Hermes Multi-Agent Architecture

## Overview

Hermes's multi-agent capabilities are divided into **5 runtime mechanisms**: 4 in-process (within a single session) + 1 cross-session persistent (Kanban):

| Mechanism                    | Trigger                  | Scope | Purpose                   |
| --------------------- | --------------------- | ---- | -------------------- |
| **Delegate Task**     | LLM tool call (the model decides autonomously) | single session | parallel subtasks, up to 3 lanes |
| **Mixture of Agents** | LLM tool call (the model decides autonomously) | single session | multi-model collaborative reasoning |
| **Background Review** | automatically triggered by a system counter             | single session | distill experience in the background → create/improve a skill |
| **send_message**      | LLM tool call         | cross-Profile (same-process gateway) | send a message to another profile |
| **Kanban**            | dispatcher tick (every 60s) | **cross-session / restart / profile** | durable task board, multi-worker collaboration |

v0.13+ introduced [[kanban-multi-agent-board]] as the **5th** mechanism: making "a project board that an AI team can actually run to completion" a first-class citizen. Kanban is not detailed on this page; it has a dedicated page.

> **When to choose Kanban, and when to choose in-process?**
> Completable in a single turn, at most 3 concurrent subtasks → delegate_task.
> Long-running iteration, must survive restarts, needs multiple profiles → Kanban.

## Trigger Mechanisms

The four mechanisms fall into two trigger categories:

### LLM Autonomous Invocation (Delegate Task / MoA)

Exactly like `web_search` and `read_file` — the model sees the tool description in the system prompt and **decides on its own**, based on the user's question, whether to call it; no code logic forces a trigger.

```text
User asks → LLM reasons → decides to call delegate_task / mixture_of_agents
                              │
                              ▼
                  run_agent._invoke_tool()
                              │
            ┌─────────────────┼──────────────────┐
            ▼                                    ▼
    delegate_task                          registry.dispatch()
    (special branch, needs                  → mixture_of_agents
     parent_agent reference injected)
```

The tool descriptions the LLM sees:

| Tool                  | Description the LLM sees (basis for the decision)                                                                            |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `delegate_task`     | *"Spawn subagents to work on tasks in isolated contexts. Only the final summary is returned."*              |
| `mixture_of_agents` | *"Route a hard problem through multiple frontier LLMs collaboratively. Makes 5 API calls — use sparingly."* |

`delegate_task` has an explicit branch in `_invoke_tool()` (line 6108) because it needs `parent_agent` injected. `mixture_of_agents` goes through the generic registry dispatch.

### System Automatic Trigger (Background Review)

**The LLM does not participate in the decision.** Two independent counters increment silently in the main loop, and once a threshold is reached they are triggered automatically **after the user has received their reply**:

```python
# run_agent.py — two independent counters

# memory review: +1 per LLM turn (line 7008)
self._turns_since_memory += 1
if self._turns_since_memory >= self._memory_nudge_interval:  # default 10
    _should_review_memory = True
    self._turns_since_memory = 0

# skill review: +1 per tool call (line 7242)
self._iters_since_skill += 1
if self._iters_since_skill >= self._skill_nudge_interval:    # default 10
    _should_review_skills = True
    self._iters_since_skill = 0
```

```text
User asks → Agent reasons + tool calls → reply delivered to user
                                        │
                                  check counters (line 9158)
                                        │
                                   over threshold? ──no──→ do nothing
                                        │
                                       yes
                                        │
                                        ▼
                              _spawn_background_review()
                              (daemon thread, non-blocking)
                                        │
                                        ▼
                                  silent AIAgent fork
                                  max_iterations=8
                                  stdout → /dev/null
                                        │
                                  review the conversation history
                                  "any trial-and-error, strategy-change lessons?"
                                        │
                              ┌─────────┴─────────┐
                              ▼                   ▼
                      skill_manage()         memory.add()
                      create/improve skill   extract durable facts
                              │                   │
                              └─────────┬─────────┘
                                        ▼
                              callback: "💾 Skill updated"
```

**Key distinction**: the user has already received the reply; the review is a background silent activity. It is like GC (garbage collection) — runs automatically on a schedule, imperceptible to the user.

## I. Delegate Task — Sub-Agent Delegation

The core multi-agent capability during agent runtime. A parent agent spawns isolated child agents to execute independent tasks.

### Core Constants

```python
# tools/delegate_tool.py
DELEGATE_BLOCKED_TOOLS = frozenset([
    "delegate_task",   # forbid recursive delegation
    "clarify",         # child agents cannot ask the user questions
    "memory",          # cannot write to the shared MEMORY.md
    "send_message",    # cannot produce cross-platform side effects (send_message is a message-delivery tool, not a multi-agent mechanism)
    "execute_code",    # child agents should reason step by step
])

MAX_DEPTH = 2                # parent(0) → child(1) → grandchild rejected(2)
MAX_CONCURRENT_CHILDREN = 3  # at most 3 parallel child agents
DEFAULT_MAX_ITERATIONS = 50  # default iteration cap per child agent
DEFAULT_TOOLSETS = ["terminal", "file", "web"]
```

### Orchestrator Role + Configurable Depth (v2026.4.18+)

`delegate_task` adds a `role` parameter, supporting `leaf` (default) and `orchestrator`:

```yaml
# config.yaml
delegation:
  max_concurrent_children: 3   # lower bound on concurrency, no upper bound
  max_spawn_depth: 1           # 1=flat (default), 2-3 unlocks nested delegation
  orchestrator_enabled: true   # global switch
```

- **leaf**: as before, the child agent cannot delegate again
- **orchestrator**: the child agent retains the `delegation` toolset and can keep spawning its own workers

**Default flat posture**: when `max_spawn_depth=1`, the orchestrator role silently downgrades to leaf. The user must proactively set `max_spawn_depth` to 2 or 3 to unlock nested delegation.

A new `DelegateEvent` enum (with legacy string backward compatibility) is added for gateway/ACP/CLI progress consumers.

### Cross-Agent File-State Coordination (v2026.4.18+)

When multiple concurrent child agents modify files at the same time, the parent agent now sees a consistent file state:
- Files written by a child agent are visible to other child agents
- When the parent agent receives the summary, it sees all child agents' file operations
- Prevents concurrent patches from being lost

### Function Signature

```python
def delegate_task(
    goal: Optional[str] = None,          # single-task mode
    context: Optional[str] = None,       # background information
    toolsets: Optional[List[str]] = None,# available toolsets
    tasks: Optional[List[Dict]] = None,  # batch mode (up to 3)
    max_iterations: Optional[int] = None,
    acp_command: Optional[str] = None,   # ACP subprocess command
    acp_args: Optional[List[str]] = None,
    parent_agent=None,                   # injected automatically by the framework
) -> str:  # returns JSON
```

Two modes:
- **Single task**: pass `goal`, execute directly (no thread-pool overhead)
- **Batch**: pass a `tasks` array, run in parallel with `ThreadPoolExecutor(max_workers=3)`

### Isolation Model

```text
Inherited from the parent Agent          Child-agent-only (fully isolated)
─────────────────                 ─────────────────────
✓ Model / Provider / API Key      ✗ conversation history (starts blank)
✓ working directory (cwd)          ✗ terminal session (independent)
✓ Credential Pool (same provider) ✗ intermediate tool calls (invisible to parent)
✓ platform / session_db reference ✗ reasoning process (invisible to parent)
✓ Max tokens / reasoning config   ✗ context files (skip_context_files=True)
                                   ✗ memory (skip_memory=True)
```

### Child-Agent Build Flow (`_build_child_agent`)

```python
def _build_child_agent(
    task_index: int,              # index within the batch
    goal: str,                    # delegation goal
    context: Optional[str],       # background
    toolsets: Optional[List[str]],# toolsets (intersected with the parent, minus the blocklist)
    model: Optional[str],         # can override the parent model
    max_iterations: int,          # independent iteration cap
    parent_agent,                 # reference to the parent Agent
    override_provider=None, override_base_url=None,
    override_api_key=None, override_api_mode=None,
    override_acp_command=None, override_acp_args=None,
):
```

**Toolset computation rule**: a child agent can never have more tools than its parent.

```text
child agent tools = (user-specified ∩ parent-available) - DELEGATE_BLOCKED_TOOLS
```

### Credential Pool Sharing

```python
def _resolve_child_credential_pool(effective_provider, parent_agent):
    # same provider → share the parent's pool (rotation synchronized)
    # different provider → load that provider's own pool
    # no pool → inherit the parent's fixed credentials
```

### Interrupt Propagation

```python
# run_agent.py — the parent Agent's interrupt() method
with self._active_children_lock:
    children_copy = list(self._active_children)
for child in children_copy:
    child.interrupt(message)  # thread-safe propagation
```

Child agents register into `_active_children` during `_build_child_agent` and deregister in the `finally` block after execution completes.

### Result Structure

The parent Agent sees only this structured summary, **not the child agents' intermediate tool calls and reasoning**:

```json
{
  "results": [
    {
      "task_index": 0,
      "status": "completed",
      "summary": "Fixed the login bug by...",
      "api_calls": 12,
      "duration_seconds": 45.3,
      "model": "qwen3.6-plus",
      "exit_reason": "completed",
      "tokens": {"input": 8432, "output": 2341},
      "tool_trace": [
        {"tool": "read_file", "args_bytes": 45, "result_bytes": 1234, "status": "ok"},
        {"tool": "patch", "args_bytes": 234, "result_bytes": 56, "status": "ok"}
      ]
    }
  ],
  "total_duration_seconds": 52.1
}
```

### ACP Heterogeneous Orchestration

Delegate to an external Agent (such as Claude Code) via the ACP protocol:

```python
delegate_task(
    goal="Refactor this module",
    acp_command="claude",
    acp_args=["--acp", "--stdio", "--model", "claude-opus-4-6"]
)
```

Hermes acts as the orchestrator, the external Agent as the executor.

---

## II. Mixture of Agents — Multi-Model Collaborative Reasoning

Not sub-agents, but **multiple external LLMs collaborating to answer the same question**.

### Architecture

```text
                    User question
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼            ▼
    Claude Opus    Gemini Pro    GPT-5.4     DeepSeek V3
    (temp=0.6)     (temp=0.6)   (temp=0.6)   (temp=0.6)
          │            │            │            │
          └────────────┼────────────┘
                       ▼
                Claude Opus aggregator
                  (temp=0.4)
                       │
                  synthesize the best answer
```

### Constants

```python
# tools/mixture_of_agents_tool.py
REFERENCE_MODELS = [
    "anthropic/claude-opus-4.6",
    "google/gemini-3-pro-preview",
    "openai/gpt-5.4-pro",
    "deepseek/deepseek-v3.2",
]
AGGREGATOR_MODEL = "anthropic/claude-opus-4.6"

REFERENCE_TEMPERATURE = 0.6     # diversity
AGGREGATOR_TEMPERATURE = 0.4    # consistency
MIN_SUCCESSFUL_REFERENCES = 1   # at least 1 success is enough to aggregate
```

### Difference from Delegate Task

|        | Delegate Task | Mixture of Agents       |
| ------ | ------------- | ----------------------- |
| **Purpose** | execute different tasks in parallel      | reason about the same question from multiple angles               |
| **Isolation** | fully isolated conversations        | shares only reference replies                 |
| **Models** | same model or overridable       | 4 references + 1 aggregator (5 API calls) |
| **Output** | independent summary per task      | a single synthesized answer                  |
| **Scenario** | research, debugging, multiple workflows    | complex math, algorithms, high-difficulty reasoning           |

---

## III. Background Review — Background Experience Distillation

During a conversation, the Agent **automatically forks a silent Agent** that reviews the conversation and creates/improves skills.

### Trigger Condition

```python
# run_agent.py
self._iters_since_skill  # +1 per tool call
self._skill_nudge_interval = 10  # trigger a review every 10 times
```

### Fork Mechanism

```python
def _spawn_background_review(self, messages_snapshot, review_memory, review_skills):
    # daemon thread (non-blocking)
    fork = AIAgent(
        model=self.model,
        provider=self.provider,
        max_iterations=8,         # lightweight, at most 8 steps
        quiet_mode=True,          # stdout → /dev/null
        conversation_history=messages_snapshot,  # snapshot of the parent conversation
        skip_context_files=True,
    )
    # the fork shares the parent's _memory_store and skill directory
    # it can call skill_manage(action='create/patch')
```

### Three Review Prompts

| Prompt | Focus |
|--------|-------|
| `_MEMORY_REVIEW_PROMPT` | extract facts worth remembering → write to MEMORY.md |
| `_SKILL_REVIEW_PROMPT` | distill reusable procedures → create/improve a skill |
| `_COMBINED_REVIEW_PROMPT` | do both memory + skill review |

### Difference from Delegate Task

| | Delegate Task | Background Review |
|---|---|---|
| **Trigger** | the Agent calls it actively | automatically triggered every 10 iterations |
| **Blocking** | blocks the parent Agent waiting for the result | daemon thread, fully non-blocking |
| **Isolation** | fully isolated | **shares** the memory store and skill directory |
| **Result** | JSON-structured summary | callback notification: "💾 Skill 'xxx' updated" |
| **Purpose** | execute user tasks in parallel | automatically distill experience, improve skills |

---

## IV. Inter-Agent Communication Mechanisms

Hermes's inter-agent communication has **no message queue, no shared memory, no IPC**—everything is done in a single process via native Python mechanisms.

### Delegate Task Communication

Parent and child agents communicate via **ThreadPoolExecutor + Future**, which is essentially an inter-thread function call:

```python
# delegate_tool.py line 619-633
# parent thread: submit tasks to the thread pool
with ThreadPoolExecutor(max_workers=MAX_CONCURRENT_CHILDREN) as executor:
    for i, t, child in children:
        future = executor.submit(
            _run_single_child,              # child-agent execution function
            task_index=i, goal=t["goal"],
            child=child, parent_agent=parent_agent,
        )
        futures[future] = i

    # parent thread: block and wait, collect whoever finishes first
    for future in as_completed(futures):
        entry = future.result()             # ← this is the "communication"
        results.append(entry)
```

```python
# inside _run_single_child (line 373)
result = child.run_conversation(user_message=goal)  # child agent runs to completion
summary = result.get("final_response") or ""         # take the return value directly
```

**For a single task it is even simpler**, no thread pool needed at all (line 612):
```python
result = _run_single_child(0, _t["goal"], child, parent_agent)
```

### Mixture of Agents Communication

MoA does not even use threads; it is **asynchronous HTTP requests + in-memory aggregation within a single thread**:

```python
# mixture_of_agents_tool.py line 311
# 4 HTTP requests issued concurrently (asyncio coroutines, not multiple threads)
model_results = await asyncio.gather(*[
    _run_reference_model_safe(model, user_prompt, REFERENCE_TEMPERATURE)
    for model in ref_models
])

# results collected into a list (a pure in-memory variable)
successful_responses = []
for model_name, content, success in model_results:
    if success:
        successful_responses.append(content)

# assemble into a prompt and send the 5th request
aggregator_system_prompt = _construct_aggregator_prompt(
    AGGREGATOR_SYSTEM_PROMPT, successful_responses
)
```

The 4 models' intermediate answers live in a list on the function stack; after aggregation they are garbage-collected and never written to disk.

### Between Child Agents

**No communication at all.** Multiple child agents run in their own threads, unaware of each other's existence, with no coordination mechanism whatsoever.

### Result Handling on Interrupt

When the user sends a new message while child agents are executing:

```python
# run_agent.py line 2527-2538
def interrupt(self, message):
    self._interrupt_requested = True
    # propagate to all running child agents
    with self._active_children_lock:
        children_copy = list(self._active_children)
    for child in children_copy:
        child.interrupt(message)    # interrupt them one by one
```

After interruption:
- The child agent returns `status: "interrupted"`, and any partial results already produced are retained in the return value
- The parent agent's `_persist_session` triggers, writing the messages (including interrupted results) into SQLite
- **But the interrupted result is not presented to the user as a valid answer**—the parent agent marks `completed: False` and proceeds to the next round to handle the new message
- The child agent itself has `persist_session=False` and does not write to the DB independently—its partial results exist in the DB as "tool-return messages within the parent agent's conversation"

### Communication Model Summary

| Mechanism | Communication Method | Concurrency Model | Intermediate-Result Storage |
|------|---------|---------|------------|
| Delegate Task | `Future.result()` (inter-thread return value) | ThreadPoolExecutor multithreading | not persisted, function return value |
| Mixture of Agents | `asyncio.gather` (async coroutine collection) | single-thread async | not persisted, in-memory list |
| Background Review | daemon-thread fire-and-forget | a separate daemon thread | writes directly to skill/memory files |

**In one sentence: all three in-session mechanisms are done within a single process, with no inter-process communication.** The only exception is the Kanban orchestration layer in section seven below—it is an independent **cross-process** multi-agent mechanism.

---

## VII. Kanban Orchestration Layer — Cross-Process Multi-Agent

The previous six sections all describe **in-session** mechanisms. The Kanban orchestrator is an **independent, cross-process** multi-agent layer: at each tick the gateway dispatcher dispatches tasks off the board and **spawns independent worker subprocesses** (`sys.executable -m hermes_cli.main`) to execute the tasks—this is true inter-process orchestration, not threads or coroutines.

### Related Files

```
hermes_cli/kanban.py             # CLI entry point and board commands
hermes_cli/kanban_db.py          # board SQLite storage, task decomposition, worker spawn
hermes_cli/kanban_decompose.py   # gateway dispatcher auto-decomposition path
hermes_cli/kanban_diagnostics.py # board health diagnostic rules
hermes_cli/kanban_specify.py     # task specification
```

### Auto-Decomposition

A newly created triage task is automatically decomposed into an executable workgraph:

- **`kanban.auto_decompose`** (default `True`) — whether to enable auto-decomposition
- **`kanban.auto_decompose_per_tick`** (default `3`) — the maximum number of tasks to decompose per dispatcher tick
- `decompose_triage_task` (`kanban_db.py:2780`) fans a triage task out into subtasks, routes them to the corresponding specialist profile based on each subtask's description, keeps the root task as the parent node, and promotes the root task to `ready` once all subtasks are `done`.

### Step-0 Profile Discovery

The orchestrator does not use a hardcoded roster of profiles; instead it uses **Step-0 profile discovery**: `_build_roster` (`kanban_decompose.py:214`) reads the configured profile roster and dynamically determines the set of available specialist profiles.

### Diagnostics and Concurrency Control

- **`stranded_in_ready` diagnostic** (`kanban_diagnostics.py:571`): detects tasks stuck in the `ready` state for a long time with no worker picking them up, with threshold `stranded_threshold_seconds` (default `1800` seconds = 30 minutes).
- **`max_spawn`** is a **live concurrency cap**, not a per-tick spawn budget—it limits the number of workers running simultaneously.

---

## V. Goal Loop — the Ralph Loop

`/goal <text>` enters *continuous goal* mode: at the end of each turn an auxiliary judge model evaluates whether it is complete; if not, it injects a continuation prompt (an ordinary user message), until done / budget / pause / cleared / a new user message preempts it.

Key points (**different** from Delegate / MoA / Background Review):

- **No fork**: runs entirely in the main session, prompt cache keeps hitting
- **Does not change the system prompt / toolset**: the continuation prompt is appended as a user message
- **Persists across turns**: the `state_meta` table `goal:<session_id>`, `/resume` continues
- **fail-OPEN**: judge error = continue, the turn budget (default 20) is the last safeguard

See [[goal-loop-architecture]] for details.

---

## VI. Kanban — Durable Collaboration Board

The **durable multi-profile board** introduced in v0.13.0 (`hermes_cli/kanban*.py` + `tools/kanban_tools.py`, ~10.9k lines).

The only **cross-session, cross-profile** collaboration mechanism:

- SQLite storage (`<root>/kanban.db`)
- a dispatcher daemon spawns worker subprocesses (independent hermes processes) from the `ready` queue
- workers write state back to the DB via 9 `kanban_*` tools
- heartbeat + reclaim + zombie detection + per-task `max_retries` + hallucination gate
- three surfaces—dashboard / `/kanban` slash / `hermes kanban` CLI—operate directly, bypassing the agent

See [[kanban-architecture]] for details.

---

## VII. Iteration Budget System

The resource-management layer shared by all multi-agent mechanisms.

### IterationBudget Class

```python
class IterationBudget:
    """Thread-safe iteration counter (run_agent.py:167-209)"""
    
    def __init__(self, max_total: int):
        self.max_total = max_total
        self._used = 0
        self._lock = threading.Lock()
    
    def consume(self) -> bool:
        """Atomic check + decrement. Called once per LLM turn."""
    
    def refund(self) -> None:
        """Refund one (refunded after an execute_code call to encourage more verification)."""
    
    @property
    def remaining(self) -> int: ...
```

### Budget Isolation

```text
Parent Agent:  IterationBudget(90)   ← default 90
Child agent A: IterationBudget(50)   ← independent, does not consume the parent's budget
Child agent B: IterationBudget(50)   ← independent
Child agent C: IterationBudget(50)   ← independent
──────────────────────────────
Theoretical total iterations: 90 + 150 = 240
```

### Budget-Pressure Warnings

```python
self._budget_caution_threshold = 0.7   # 70% — "start wrapping up"
self._budget_warning_threshold = 0.9   # 90% — "respond immediately"
```

The warnings are injected into the tool-result JSON (without breaking the message structure or invalidating the prompt cache).

---

## VI. Configuration

```yaml
# config.yaml
delegation:
  provider: openrouter            # optional: use a dedicated provider for child agents
  model: google/gemini-3-flash    # optional: use a cheap model for child agents
  max_iterations: 50              # max iterations per child agent
  reasoning_effort: low           # optional: control child-agent reasoning depth (low/medium/high/xhigh)
  # or specify the endpoint directly
  base_url: https://api.openai.com/v1
  api_key: sk-xxx
```

### Usage Examples

```python
# single task
delegate_task(
    goal="Debug the login failure issue",
    context="User reports 500 error on /api/login",
    toolsets=["terminal", "file"]
)

# 3 tasks in parallel
delegate_task(tasks=[
    {"goal": "Fix login bug", "toolsets": ["terminal", "file"]},
    {"goal": "Update API docs", "toolsets": ["terminal", "file"]},
    {"goal": "Run test suite", "toolsets": ["terminal"]},
])

# multi-model collaborative reasoning
mixture_of_agents(user_prompt="What is the strongest known result toward proving P ≠ NP?")
```

## The Two Levels of Multi-Agent

Hermes actually has two multi-agent approaches, serving different scenarios:

|                  | in-session multi-agent (this page)   | multi-Profile                 |
| ---------------- | --------------------- | ------------------------- |
| granularity               | subtasks within a single session             | fully independent agent instances            |
| context              | the child agent inherits the parent agent's conversation | fully isolated, mutually invisible                 |
| terminal backend | inherits the parent agent, **cannot switch**    | each Profile is **configured independently**       |
| memory               | shared (the same MemoryManager) | each has its own MEMORY.md / USER.md |
| model               | can differ                  | can differ                      |
| collaboration mode             | automatic dispatch + result return back           | manual switching, no automatic collaboration                |

**In-session multi-agent is "one brain directing many hands"**—suited to parallel division of labor within a single task.

**Multi-Profile is "multiple independent people each managing their own"**—suited to isolating different security boundaries, models, and skill sets by function. For example: the `coder` Profile uses the `local` backend for everyday development, and the `ops` Profile uses the `docker` backend for dangerous operations.

### Can multiple Profiles communicate with each other?

**There is no native communication channel.** Each Profile is an independent process, independent DB, independent memory, unaware of the others' existence.

But they can interact indirectly **via messaging platforms**—two Profiles each bind a bot, in the same channel:

```text
Profile A (Bot A) → send_message tool actively sends a message to the channel
                              ↓
                      Discord / Slack channel (message relay)
                              ↓
Profile B (Bot B) → ALLOW_BOTS=all → receives it, handled as an ordinary user message
```

Both Discord and Slack support the `allow_bots` configuration (three modes: none/mentions/all):

```bash
# Discord — Bot B's .env
DISCORD_ALLOW_BOTS=none       # default: ignore all bot messages
DISCORD_ALLOW_BOTS=mentions   # only receive bot messages that @-mention itself
DISCORD_ALLOW_BOTS=all        # receive all bot messages

# Slack — Bot B's .env
SLACK_ALLOW_BOTS=none         # same as above
SLACK_ALLOW_BOTS=mentions
SLACK_ALLOW_BOTS=all
```

Discord also has **multi-bot filtering**: a message that @-mentions other bots but not itself is automatically skipped, avoiding mutual interference in multi-bot channels.

**Note**: this is not an inter-agent communication feature designed by Hermes; it is two independent bots happening to interact via platform messages. There is latency, no transactional guarantees, and it is prone to infinite loops (A sends → B replies → A replies again → infinite loop), so use it with care for loop control.

See → [[configuration-and-profiles]]

## IV. Durable Kanban — Multi-Worker Collaboration Board (v0.13.0+)

The **v0.13.0 Tenacity Release** reworked Kanban into a **truly durable, cross-Profile, reliable** multi-agent work board. Source: `hermes_cli/kanban.py` (2677 lines) + `hermes_cli/kanban_db.py` (6286 lines) + `tools/kanban_tools.py` + `plugins/kanban/`.

### Triggering and Usage

```
hermes kanban add "task title" --workspace path/to/repo --profile worker
hermes kanban dispatch                 # one pass: reclaim expired → promote ready → spawn worker
hermes dashboard                       # visualize the board
/kanban …                              # slash command (used by CLI/gateway too)
```

### Worker Lifecycle Invariants

| Mechanism | Verification Location |
|------|---------|
| **Heartbeat + TTL** | `tools/kanban_tools.py:547-580` `_handle_heartbeat()`; claim expires → auto-reclaim |
| **Zombie detection** | separate paths for macOS/Linux, detect darwin zombie workers |
| **Auto-block on exit-without-complete** | the dispatcher counts an abnormal exit as a failure |
| **Per-task `max_retries`** | `hermes_cli/kanban_db.py:647-652` — `max_retries=1` blocks on the first failure; `max_retries=3` allows 2 retries. `hermes_cli/kanban.py:1281-1306` `--max-retries` CLI flag |
| **Task-ownership enforcement** | a worker must own a task to reclaim/transfer it; validated before destructive tool calls |
| **Hallucination gate** | `plugins/kanban/dashboard/plugin_api.py:217` — "I'm done" but no evidence in the database → enters recovery in the `completion_blocked_hallucination` state |

### KANBAN_GUIDANCE — Lifecycle Contract

`agent/system_prompt.py:34,120` injects the `KANBAN_GUIDANCE` string into the system prompt. The lifecycle constraint that every worker sees—"I belong to a board and must go from claim → working → complete/block"—all comes from this one place; `hermes_cli/kanban_db.py:5213,5368,5377` repeatedly emphasize "it's already in the system prompt, tool calls no longer echo it".

### Multi-Project / Cross-Profile Sharing

One machine, multiple boards, sharing the board / workspace / worker log across profiles. The dashboard inline create form includes workspace kind + path, a home-channel notification toggle, and tenant filtering. A generic diagnostics engine uniformly identifies task-distress signals.

## V. `/goal` Ralph Loop — Cross-Turn Durable Goal (v0.13.0+)

Source: `hermes_cli/goals.py` (762 lines) + `hermes_cli/commands.py:105` (`/goal` registration) + `:107` (`/subgoal` registration).

### How It Works

```
/goal <goal + success criteria>
   │
   ▼
inject the goal block into the system prompt (every turn)
   │
   ▼
Agent works → completes one turn
   │
   ▼
goal judge scores (`hermes_cli/goals.py:298 _goal_judge_max_tokens()`)
   │
   ▼
DONE? ──no──→ continue to the next turn (with judge feedback)
   │
   yes
   ▼
Loop terminates
```

### `/subgoal <text>` — Mid-Loop Appending of Success Criteria

`hermes_cli/goals.py:79,86,118,123,156`: while `/goal` is half-way through, use `/subgoal` to **append** additional criteria into the judge. The full `/subgoal {show, append, remove, clear}` subcommand is in `cli.py`. The judge counts all user-appended criteria into the DONE decision, without needing to restart the loop.

## Multi-Agent Control Plane — `/handoff` / `/steer` / `/queue` (v0.13.0+)

`hermes_cli/commands.py:82,101,103`:

- **`/handoff <profile|platform>`** (since v0.13, upgraded to live session migration in v0.14) — migrates the current session as a whole to the target profile / model / persona; messages, tool calls, and context are carried over intact
- **`/steer <text>`** — injects a course-correction instruction into a **running** agent (without interrupting it), verified by `tests/gateway/test_steer_command.py`
- **`/queue <text>`** — queues a follow-up instruction into the in-flight agent, automatically pulled out when it finishes the current turn

ACP exposes `/steer` + `/queue` in sync (`tests/gateway/test_steer_command.py`), so Zed / VS Code / JetBrains users can steer an in-flight agent.

## Related Pages

- [[multi-agent-kanban]] — distributed collaboration across sessions / machines (since v0.13.0)
- [[goal-loop-and-steering]] — automatic follow-up Ralph loop within the same session (since v0.13.0)
- [[configuration-and-profiles]] — multi-Profile architecture (another multi-agent approach)
- [[tool-registry-architecture]] — child agents obtain a restricted toolset via the registry
- [[auxiliary-client-architecture]] — child agents can be configured with an independent auxiliary model
- [[credential-pool-and-isolation]] — credential pool sharing and rotation
- [[skills-system-architecture]] — Background Review, kanban-orchestrator/worker skills
- [[trajectory-and-data-generation]] — Batch Runner (a Nous-internal training tool, not part of the Agent runtime)
- [[2026-05-07-update]] — Kanban's first release (v0.13.0)
- [[2026-05-11-update]] — Kanban security + worker mode fixes

## Related Files

- `tools/delegate_tool.py` — sub-agent delegation implementation
- `tools/mixture_of_agents_tool.py` — multi-model collaborative reasoning
- `tools/send_message_tool.py` — cross-platform message delivery (not part of multi-agent, classified under messaging-gateway)
- `tools/kanban_tools.py` — Kanban worker / orchestrator tools
- `hermes_cli/kanban_db.py` — Kanban SQLite store
- `hermes_cli/kanban_diagnostics.py` — diagnostics engine
- `hermes_cli/kanban_specify.py` — spec auto-enrichment
- `run_agent.py` — IterationBudget class, Background Review, interrupt propagation
- `hermes_cli/kanban.py` / `kanban_db.py` / `kanban_decompose.py` / `kanban_diagnostics.py` / `kanban_specify.py` — the cross-process Kanban orchestration layer
</content>
