---
title: /goal and /subgoal (Ralph Loop)
created: 2026-05-22
type: concept
tags: [goal, ralph-loop, slash-command, persistence, judge, autonomous]
sources: [hermes_cli/goals.py, hermes_cli/config.py, cli.py, gateway/run.py, tui_gateway/server.py]
---

# `/goal` and `/subgoal` (Ralph Loop)

## Overview

`/goal` makes "keep working until the goal is complete" a first-class citizen. After the user sets a standing goal, at the end of each turn an auxiliary LLM **judge** evaluates whether it has been achieved:

- **Achieved** → stop and tell the user
- **Not achieved** → automatically inject "continue advancing the goal" as the next turn's user message

This is the official implementation of the **Ralph loop** pattern, introduced in Hermes v0.13 (`#18262/#18275`), with `/subgoal` completed in v0.14 (`#25449`).

> Key invariant: the continuation prompt is an ordinary user message and never touches the system prompt → **protects the prompt cache**.

Source: `hermes_cli/goals.py` (762 lines) + hooks in three places (CLI/Gateway/TUI).

---

## User Interface

### `/goal`

| Subcommand | Behavior |
|--------|------|
| `/goal <text>` | set a new goal, immediately injecting the goal text as the first-turn user message |
| `/goal status` | show the current goal status (active/paused/done), turns used, subgoals |
| `/goal pause` | pause manually (can be resumed) |
| `/goal resume` | unpause, optionally resetting the turn budget |
| `/goal clear` / `stop` / `done` | clear the goal |

### `/subgoal`

| Subcommand | Behavior |
|--------|------|
| `/subgoal` | list the current subgoals |
| `/subgoal <text>` | append a criterion |
| `/subgoal remove <n>` | remove the nth one (1-based) |
| `/subgoal clear` | clear all |

Subgoals are **constraints**: each must have concrete evidence in the agent's response to be considered complete. The judge explicitly requires that "vague statements like 'all requirements met' are not accepted".

---

## Core Data: `GoalState`

`hermes_cli/goals.py:142-161`

```python
@dataclass
class GoalState:
    goal: str                              # goal text
    status: str                            # active / paused / done / cleared
    turns_used: int                        # turns already used
    max_turns: int                         # budget (default 20)
    created_at: float
    last_turn_at: float
    last_verdict: str                      # done / continue / skipped
    last_reason: str                       # reason given by the judge
    paused_reason: str                     # reason for auto-pause
    consecutive_parse_failures: int        # count of judge-output parse failures
    subgoals: List[str]                    # criteria the user added along the way
```

Serialization: `to_json()` / `from_json()` at `goals.py:163-185`, with backward-compatible deserialization.

---

## Persistence

Stored in the SessionDB `state_meta` table, key `goal:<session_id>`:

```python
save_goal(session_id, state)   # goals.py:260-270
load_goal(session_id)          # goals.py:239-257
clear_goal(session_id)         # goals.py:273-279
```

**When saved**: after each judge invocation (`goals.py:727`) + on any state change (set/pause/complete/clear/add subgoal/remove subgoal).

The SessionDB connection is cached by `hermes_home` path (`goals.py:206-236`), ensuring correctness across profile switches.

---

## Judge

`judge_goal(goal, last_response, timeout=30, subgoals=None) → (verdict, reason, parse_failed)`
Location: `goals.py:371-463`

### Flow

1. **Empty validation** (`goals.py:398-402`): goal or response is empty → return `"continue"`, skipping the judge call
2. **Client resolution** (`goals.py:410-417`): `auxiliary_client.get_text_auxiliary_client("goal_judge")` routes the judge model
   - no client available → return `"continue"` (**fail-open**)
3. **Prompt selection** (`goals.py:419-437`)
   - with subgoals → `JUDGE_USER_PROMPT_WITH_SUBGOALS_TEMPLATE` (goals.py:120-134)
   - otherwise → `JUDGE_USER_PROMPT_TEMPLATE` (goals.py:111-116)
4. **API call** (`goals.py:439-450`): temperature=0, system prompt `JUDGE_SYSTEM_PROMPT` (goals.py:95-108), max_tokens defaults to 4096, timeout 30s
5. **Parsing** (`_parse_judge_response`, `goals.py:322-368`): a single line of JSON `{"done": <bool>, "reason": "<text>"}`
   - tolerates markdown fences
   - tolerates leading prose
   - the strings `"true"/"yes"/"1"/"done"` are auto-converted to bool
   - **parse failure → `parse_failed=True`**, verdict=continue (fail-open)

### Judge System Prompt (excerpt)

```
A goal is DONE only when:
- The response explicitly confirms the goal was completed, OR
- The response clearly shows the final deliverable was produced, OR
- The response explains the goal is unachievable / blocked / needs user input
  (treat this as DONE with reason describing the block).

Otherwise the goal is NOT done — CONTINUE.

Reply ONLY with a single JSON object on one line:
{"done": <true|false>, "reason": "<one-sentence rationale>"}
```

### Judge Prompt (key sentence when subgoals are present)

> *For each numbered criterion above, find concrete evidence in the agent's response that the criterion is satisfied. Do not accept generic phrases like 'all requirements met' or 'implying it was done' — require specific evidence (a file contents excerpt, an output line, a command result). If ANY criterion lacks specific evidence in the response, the goal is NOT done — return CONTINUE.*

---

## Continuation Prompt Templates

### Without subgoals (`goals.py:71-77`)
```
[Continuing toward your standing goal]
Goal: {goal}

Continue working toward this goal. Take the next concrete step. If you believe
the goal is complete, state so explicitly and stop. If you are blocked and
need input from the user, say so clearly and stop.
```

### With subgoals (`goals.py:82-92`)

Includes the numbered subgoal list + wording that all must be satisfied.

**These are all ordinary user messages**, injected as the next turn's input. Not touching the system prompt = not breaking the prompt cache.

---

## Auto-Pause

### Budget Exhausted (`goals.py:711-725`)

When `turns_used >= max_turns`:
- status → `paused`
- paused_reason → `"turn budget exhausted (n/20)"`
- prompts the user to `/goal resume` or `/goal clear`

### Consecutive Judge Parse Failures (`goals.py:687-709`)

When `consecutive_parse_failures` reaches `DEFAULT_MAX_CONSECUTIVE_PARSE_FAILURES` (default 3):
- status → `paused`
- paused_reason → `"judge model returned unparseable output N turns in a row"`
- prompts the user to configure a more rigorous model for `auxiliary.goal_judge`

### User Ctrl+C Interrupt (`cli.py:8944-8953`)

When a turn is interrupted by Ctrl+C → no judgment, pause directly.

---

## Three Hook Sites

`/goal` + `/subgoal` are registered in the CLI, Gateway, and TUI with consistent semantics:

| Surface | Hook location |
|---------|----------|
| CLI | `cli.py:8152-8154` (dispatch) + `_handle_goal_command` (8739-8804) + `_handle_subgoal_command` (8805-8879) + `_maybe_continue_goal_after_turn` (8880-8995) |
| Gateway | `gateway/run.py:10608` `_post_turn_goal_continuation()` |
| TUI Gateway | `tui_gateway/server.py:3477` |

### CLI Continuation Flow (`_maybe_continue_goal_after_turn`)

1. Check that the goal is active (line 8901)
2. Check preemption: if a real user message is already queued → defer the judge (line 8914-8935)
3. Check interruption: Ctrl+C → auto-pause (line 8944-8953)
4. Extract the last assistant response (line 8955-8974)
5. Skip empty responses (line 8980)
6. `mgr.evaluate_after_turn(last_response, user_initiated=True)` (line 8983)
7. Print the status message
8. If the verdict is continue → enqueue the continuation prompt into `_pending_input`

The Gateway uses a `MessageEvent` FIFO queue to achieve the same preemption semantics.

---

## Configuration

### config.yaml

```yaml
goals:
  max_turns: 20    # default turn budget per /goal

auxiliary:
  goal_judge:
    provider: openrouter        # a model recommended for rigorous JSON output
    model: google/gemini-3-flash-preview
    max_tokens: 4096            # needed for reasoning models (hidden tokens come first), default 4096
```

`max_tokens` defaults to 4096 rather than 200: reasoning models such as DeepSeek-V4 / QwQ first emit a large amount of hidden tokens before writing JSON, so 200 tokens would get truncated.

### Constants (`goals.py:47-68`)

| Constant | Value | Description |
|------|-----|------|
| `DEFAULT_MAX_TURNS` | 20 | default turn budget |
| `DEFAULT_JUDGE_TIMEOUT` | 30.0 | judge API timeout (seconds) |
| `DEFAULT_JUDGE_MAX_TOKENS` | 4096 | judge output token budget |
| `_JUDGE_RESPONSE_SNIPPET_CHARS` | 4000 | character cap on the response sent to the judge |
| `DEFAULT_MAX_CONSECUTIVE_PARSE_FAILURES` | 3 | pause threshold |

---

## Relationship with conversation_loop

**No direct dependency.** `conversation_loop.py` does not import `goals`. Continuation is entirely **post-turn**:

```
run_conversation(agent, user_msg, ...) → returns {final_response, ...}
        │
        ▼
  caller extracts final_response
        │
        ▼
  mgr.evaluate_after_turn(final_response) → {should_continue, status_msg}
        │
        ▼
  if should_continue → enqueue the continuation prompt as a new user_msg
        │
        ▼
  the next run_conversation() automatically runs with the continuation prompt
```

This **caller-driven** design:

1. Requires no change to the agent loop
2. Does not pollute the system prompt → the prompt cache stays intact
3. Real-time user input naturally preempts (a real user message is queued ahead of the continuation)

---

## Design Principles

1. **Fail-open**: when the judge errors (API/parse) → default to continue, never a false-positive done. The turn budget is the backstop
2. **Don't change the system prompt**: continuation is a user message, preserving the cache
3. **User preemption**: a real user message automatically bumps the continuation
4. **CLI / Gateway / TUI fully aligned**: the same set of semantics
5. **Stateless judge**: invoked independently each turn, carries no history, temperature=0
6. **Subgoals are constraints, not side quests**: all must have evidence, otherwise continue

---

## File Index

| Function | File : line |
|------|-----------|
| Design-rationale doc thread | `goals.py:1-28` |
| Constants | `goals.py:47-68` |
| Prompt templates | `goals.py:71-134` |
| Judge system prompt | `goals.py:95-108` |
| GoalState dataclass | `goals.py:142-161` |
| Persistence functions | `goals.py:239-280` |
| Judge response parsing | `goals.py:322-368` |
| `judge_goal()` | `goals.py:371-463` |
| `GoalManager` class | `goals.py:471-748` |
| `evaluate_after_turn` | `goals.py:620-737` |
| `add_subgoal` | `goals.py:573-586` |
| `remove_subgoal` | `goals.py:588-599` |
| `render_subgoals_block` | `goals.py:189-194` |
| config schema | `hermes_cli/config.py:1260-1266` |
| CLI dispatch | `cli.py:8152-8154` |
| `_handle_goal_command` | `cli.py:8739-8804` |
| `_handle_subgoal_command` | `cli.py:8805-8879` |
| `_get_goal_manager` | `cli.py:8706-8737` |
| Post-turn CLI hook | `cli.py:8880-8995` |
| Post-turn Gateway hook | `gateway/run.py:_post_turn_goal_continuation` @ 10608 |
| Gateway GoalManager binder | `gateway/run.py` @ 10397, 10416 |
| Post-turn TUI hook | `tui_gateway/server.py` @ 3477 |
| TUI GoalManager binder | `tui_gateway/server.py` @ 4862, 4875 |
| Tests | `tests/hermes_cli/test_goals.py` |

---

*Last verified: 2026-05-22, HEAD `09afafb87`*
