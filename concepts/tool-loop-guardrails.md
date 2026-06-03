---
title: Tool Call Loop Guardrails
created: 2026-05-04
updated: 2026-05-04
type: concept
tags: [guardrails, tool-loop, safety, controller, warning-first]
sources: [agent/tool_guardrails.py, run_agent.py, tests/agent/test_tool_guardrails.py]
---

# Tool Call Loop Guardrails

## Overview

`agent/tool_guardrails.py` (455 lines) implements a **pure functional controller** that tracks the agent's tool call patterns within each turn and, when it detects a "loop", issues a warning (default) or a hard stop (opt-in). Design principle: **warning-first** — by default it only warns and does not block; a hard stop must be explicitly enabled.

Source:

```
agent/tool_guardrails.py:1-7
The controller in this module is intentionally side-effect free: it tracks
per-turn tool-call observations and returns decisions. Runtime code owns
whether those decisions become warning guidance, synthetic tool results, or
controlled turn halts.
```

## The Three Loop Patterns

### 1. Exact Failure Loop — Repeated failures with the same args

Signature = `(tool_name, sha256(canonical_json(args)))`. Cumulative failure count for calls with the same signature.

| Trigger | Default threshold | Behavior |
|------|---------|------|
| `exact_failure_warn_after` | 2 | warn |
| `exact_failure_block_after` | 5 | block (only when hard_stop_enabled=true) |

### 2. Same Tool Failure Loop — Failures with the same tool, any args

Aggregates the failure count for that tool within the turn by `tool_name`.

| Trigger | Default threshold | Behavior |
|------|---------|------|
| `same_tool_failure_warn_after` | 3 | warn |
| `same_tool_failure_halt_after` | 8 | halt (only when hard_stop_enabled=true) |

### 3. Idempotent No-Progress Loop — Read-only tool with same args and same result

Applies only to `IDEMPOTENT_TOOL_NAMES` (read_file / search_files / web_search / web_extract / session_search / browser_snapshot / mcp_filesystem_*). The result is hashed via `_result_hash()` — first normalized through `safe_json_loads`, then sha256.

| Trigger | Default threshold | Behavior |
|------|---------|------|
| `no_progress_warn_after` | 2 | warn |
| `no_progress_block_after` | 5 | block (only when hard_stop_enabled=true) |

## Tool Classification

`tool_guardrails.py:19-59`:

```python
IDEMPOTENT_TOOL_NAMES = frozenset({
    "read_file", "search_files",
    "web_search", "web_extract",
    "session_search",
    "browser_snapshot", "browser_console", "browser_get_images",
    "mcp_filesystem_read_file", "mcp_filesystem_read_text_file",
    "mcp_filesystem_read_multiple_files",
    "mcp_filesystem_list_directory", "mcp_filesystem_list_directory_with_sizes",
    "mcp_filesystem_directory_tree",
    "mcp_filesystem_get_file_info",
    "mcp_filesystem_search_files",
})

MUTATING_TOOL_NAMES = frozenset({
    "terminal", "execute_code", "write_file", "patch",
    "todo", "memory", "skill_manage",
    "browser_click", "browser_type", "browser_press",
    "browser_scroll", "browser_navigate",
    "send_message", "cronjob", "delegate_task", "process",
})
```

`_is_idempotent()` performs a double check: first it excludes mutating tools, then it confirms membership in the idempotent set. Tools without a label (MCP/plugins) are never treated as idempotent, so no-progress detection will not misfire on them.

## Decision Structures

### `ToolGuardrailDecision` (`tool_guardrails.py:143-172`)

```python
@dataclass(frozen=True)
class ToolGuardrailDecision:
    action: str = "allow"  # allow | warn | block | halt
    code: str = "allow"
    message: str = ""
    tool_name: str = ""
    count: int = 0
    signature: ToolCallSignature | None = None

    @property
    def allows_execution(self) -> bool:
        return self.action in {"allow", "warn"}

    @property
    def should_halt(self) -> bool:
        return self.action in {"block", "halt"}
```

**Key properties**: `warn` still allows execution (`allows_execution=True`); it only attaches runtime guidance. `block` intercepts before the call, and `halt` stops the turn after the call.

### `ToolCallSignature` (`tool_guardrails.py:126-141`)

```python
@dataclass(frozen=True)
class ToolCallSignature:
    tool_name: str
    args_hash: str   # sha256 of canonical_tool_args(args)
```

`canonical_tool_args` serializes with `sort_keys=True, separators=(",", ":"), default=str`, ensuring the result is independent of args order. `to_metadata()` exposes only the hash and **does not expose raw args** to telemetry.

## Workflow

`ToolCallGuardrailController` runs `reset_for_turn()` at the start of each turn:

```python
def reset_for_turn(self):
    self._exact_failure_counts: dict[ToolCallSignature, int] = {}
    self._same_tool_failure_counts: dict[str, int] = {}
    self._no_progress: dict[ToolCallSignature, tuple[str, int]] = {}
    self._halt_decision: ToolGuardrailDecision | None = None
```

### `before_call(tool_name, args)`

`tool_guardrails.py:238-280`. Checks **only when `hard_stop_enabled=True`**.
- If the signature's exact_failure_count ≥ block threshold → return `block`, record `_halt_decision`.
- If the tool is idempotent and the no_progress repeat_count ≥ block threshold → return `block`.
- Otherwise `allow`.

### `after_call(tool_name, args, result, failed=None)`

`tool_guardrails.py:282-375`.

**Failure path**:
1. The signature's `_exact_failure_counts +1`
2. The tool's `_same_tool_failure_counts +1`
3. Clear the no_progress record for that signature
4. Check same_tool halt → halt threshold → `halt`
5. Check exact warn threshold → `warn`
6. Check same_tool warn threshold → `warn`

**Success path**:
1. Clear the exact_failure / same_tool counts
2. If not idempotent → `allow`
3. Compute `_result_hash(result)` and compare with the previous record for that signature:
   - Same → `repeat_count +1`
   - Different → `repeat_count = 1`
4. `repeat_count ≥ no_progress warn threshold` → `warn`

## Failure Detection

`classify_tool_failure()` (`tool_guardrails.py:188-218`) mirrors `agent.display._detect_tool_failure`, **guaranteeing that the guardrail's judgment is consistent with the `[error]` label the user sees in the CLI**. On the production path, `run_agent.py` always passes `failed=` explicitly; this function is a fallback for tests and tools.

Special handling:
- `terminal`: parse the result as a dict; `exit_code != 0` counts as a failure
- `memory`: `success: false` + `"exceed the limit"` → `[full]`
- Generic: `"error"` / `"failed"` / starting with `Error` → `[error]`

## Output

### `toolguard_synthetic_result(decision)` — synthesizes a tool result when blocking

```python
def toolguard_synthetic_result(decision):
    return json.dumps({
        "error": decision.message,
        "guardrail": decision.to_metadata(),
    }, ensure_ascii=False)
```

Replaces the real tool call, keeping the agent's tool result history complete.

### `append_toolguard_guidance(result, decision)` — appends runtime guidance on warn/halt

```
[Tool loop warning: repeated_exact_failure_warning; count=3; <message>]
```

or

```
[Tool loop hard stop: same_tool_failure_halt; count=8; <message>]
```

Appended to the end of the original result, so the agent sees a self-reflection hint during its next reasoning step.

## Configuration

```yaml
# config.yaml
tool_loop_guardrails:
  warnings_enabled: true       # default true
  hard_stop_enabled: false     # default false (opt-in)
  warn_after:
    exact_failure: 2
    same_tool_failure: 3
    idempotent_no_progress: 2
  hard_stop_after:
    exact_failure: 5
    same_tool_failure: 8
    idempotent_no_progress: 5
```

`ToolCallGuardrailConfig.from_mapping` (`tool_guardrails.py:82-123`) supports both the new nested keys and the old flat keys for backward compatibility. `_positive_int` provides a fallback, and illegal values revert to the defaults.

## Design Philosophy

> **warnings_enabled: true, hard_stop_enabled: false**
>
> Warnings are on by default and hard stops are off by default, so interactive CLI/TUI sessions receive gentle hints unless the user explicitly enables circuit-breaker behavior in config.yaml.

— `tool_guardrails.py:71-72`

Rationale: **a hard stop would damage the agent's ability to explore**. Loop detection can produce false positives; a warning lets the model decide on its own whether to adjust its strategy. Only in scenarios with no one watching — such as batch / cron / long-running tasks — should it be escalated to a hard stop.

## Verifying PRs

- `58b8996` `fix(agent): add tool-call loop guardrails`
- `0704589` `fix(agent): make tool loop guardrails warning-first`
- `8fa44b1` `fix(guardrails): preserve display _detect_tool_failure semantics`

## Related Concepts

- [[tool-registry-architecture]] — Central tool registry; guardrails intercept at the dispatch boundary
- [[interrupt-and-fault-tolerance]] — The division of labor between error_classifier and tool_guardrails: the classifier handles **single-error classification**, while guardrails handle **repeated multi-call patterns**
- [[parallel-tool-execution]] — Parallel execution does not affect guardrails; the per-turn controller is a single-threaded aggregator
