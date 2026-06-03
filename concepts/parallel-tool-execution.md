---
title: Parallel Tool Execution System
created: 2026-04-07
updated: 2026-05-18
type: concept
tags: [architecture, tool, performance, concurrency]
sources: [hermes-agent source code analysis 2026-04-07]
---

# Parallel Tool Execution System — Intelligent Concurrency-Safety Detection

## Design Rationale

Modern LLMs frequently return multiple tool calls in a single response (parallel tool calling). Hermes's design goal is to **maximize parallelism while guaranteeing safety, reducing total wait time**.

The traditional approach is either fully serial (slow) or fully parallel (dangerous). Hermes adopts an intelligent parallelization strategy based on **three-layer safety detection plus path-scope analysis**.

## Core Architecture

### 1. Tool Classification System

```python
# Tools that can never be parallelized (interactive / user-facing)
_NEVER_PARALLEL_TOOLS = frozenset({"clarify"})

# Read-only tools, no shared mutable state
_PARALLEL_SAFE_TOOLS = frozenset({
    "ha_get_state", "ha_list_entities", "ha_list_services",
    "read_file", "search_files", "session_search",
    "skill_view", "skills_list",
    "vision_analyze", "web_extract", "web_search",
})

# File tools: can parallelize but paths must not conflict
_PATH_SCOPED_TOOLS = frozenset({"read_file", "write_file", "patch"})

# Maximum number of concurrent worker threads
_MAX_TOOL_WORKERS = 8
```

### 2. Concurrency-Safety Detection Algorithm

```python
def _should_parallelize_tool_batch(tool_calls) -> bool:
    """Decide whether a batch of tool calls can be safely parallelized"""
    
    # 1. A single tool needs no parallelization
    if len(tool_calls) <= 1:
        return False
    
    # 2. Contains a never-parallel tool → downgrade to serial
    tool_names = [tc.function.name for tc in tool_calls]
    if any(name in _NEVER_PARALLEL_TOOLS for name in tool_names):
        return False
    
    # 3. Path-scope check (file tools)
    reserved_paths: list[Path] = []
    for tool_call in tool_calls:
        tool_name = tool_call.function.name
        function_args = json.loads(tool_call.function.arguments)
        
        if tool_name in _PATH_SCOPED_TOOLS:
            scoped_path = _extract_parallel_scope_path(tool_name, function_args)
            if scoped_path is None:
                return False  # Cannot parse path → downgrade to serial
            if any(_paths_overlap(scoped_path, existing) for existing in reserved_paths):
                return False  # Path conflict → downgrade to serial
            reserved_paths.append(scoped_path)
            continue
        
        if tool_name not in _PARALLEL_SAFE_TOOLS:
            # Unknown tool → give it one more chance: check if it is a parallelizable MCP tool
            if not _is_mcp_tool_parallel_safe(tool_name):
                return False  # Still unsafe → conservatively downgrade to serial
    
    return True  # All checks passed → safe to parallelize
```

The concurrency-safety detection algorithm is implemented in `agent/tool_dispatch_helpers.py`; `_should_parallelize_tool_batch()` is defined at line 103.

### 2.1 Parallel Exemption for MCP Tools

A tool that is not in the `_PARALLEL_SAFE_TOOLS` list is not necessarily downgraded immediately. `agent/tool_dispatch_helpers.py:141-143` calls `_is_mcp_tool_parallel_safe()`, which delegates to `is_mcp_tool_parallel_safe()` in `tools/mcp_tool.py`:

- If the tool comes from an MCP server configured with `supports_parallel_tool_calls: true`, it is **treated as parallelizable**.
- Such servers are registered in the `_parallel_safe_servers` set in `tools/mcp_tool.py`.
- All other MCP tools are still conservatively downgraded to serial execution.

See [[mcp-and-plugins]] for details.

### 3. Path Conflict Detection

```python
def _paths_overlap(left: Path, right: Path) -> bool:
    """Decide whether two paths may point to the same subtree"""
    left_parts = left.parts
    right_parts = right.parts
    
    # Use the length of the shorter path as the common-prefix length
    common_len = min(len(left_parts), len(right_parts))
    return left_parts[:common_len] == right_parts[:common_len]
```

**Examples:**
- `/root/wiki/index.md` and `/root/wiki/log.md` → no conflict (can parallelize)
- `/root/wiki/index.md` and `/root/wiki/index.md` → conflict (serial)
- `/root/wiki/` and `/root/wiki/concepts/` → conflict (serial, parent directory overlaps)

## Parallel Execution Implementation

```python
if _should_parallelize_tool_batch(tool_calls):
    # Parallel execution: use ThreadPoolExecutor
    with concurrent.futures.ThreadPoolExecutor(
        max_workers=_MAX_TOOL_WORKERS
    ) as executor:
        futures = {
            executor.submit(_execute_single_tool, tc): tc
            for tc in tool_calls
        }
        for future in concurrent.futures.as_completed(futures):
            tool_call = futures[future]
            result = future.result()
            # process result...
else:
    # Serial execution: process in order
    for tool_call in tool_calls:
        result = _execute_single_tool(tool_call)
        # process result...
```

## Safe Downgrade Strategy

Hermes adopts a **conservative default** strategy: any uncertainty downgrades to serial execution.

| Detection Item | Failure Condition | Reason for Downgrade |
|--------|----------|----------|
| Never-parallel tool | Contains `clarify` | User interaction must be serial |
| Path parsing failure | Cannot parse JSON arguments | Safety cannot be verified |
| Path overlap | File paths share a common prefix | Avoid race conditions |
| Unknown tool | Not in safe list and not a parallelizable MCP tool | Conservative default |
| Non-dict arguments | Arguments are not a dict | Scope cannot be analyzed |

## Advantages Analysis

### Performance Gains

| Scenario | Serial Time | Parallel Time | Speedup |
|------|----------|----------|--------|
| 3 read-only tools | 3 × wait time | max(wait time) | ~3x |
| 5 independent file operations | 5 × wait time | max(wait time) | ~5x |
| Mixed scenario (2 parallel + 1 serial) | 3 × wait | 2 × wait | ~1.5x |

### Safety Guarantees

1. **Zero race conditions** — path-overlap detection prevents simultaneous writes to the same file
2. **Conservative default** — unknown situations downgrade to serial, never error out
3. **User-interaction protection** — tools like `clarify` are always serial, avoiding confusion
4. **Maximum thread limit** — 8 worker threads prevent resource exhaustion

### Comparison with Other Agent Frameworks

| Feature | Hermes | Cursor/Claude | OpenCode |
|------|--------|---------------|----------|
| Parallel tool execution | ✅ intelligent detection | ✅ fully parallel | ✅ fully parallel |
| Path conflict detection | ✅ prefix-overlap check | ❌ none | ❌ none |
| Conservative downgrade | ✅ serial when uncertain | ❌ possible race | ❌ possible race |
| Configurable thread count | ✅ _MAX_TOOL_WORKERS | ❌ fixed | ❌ fixed |

## Configuration Guide

### Environment Variables

```bash
# No environment-variable control; hardcoded in run_agent.py
# May be added in the future:
# HERMES_MAX_TOOL_WORKERS=8
# HERMES_PARALLEL_TOOLS=true/false
```

### Customizing the Parallelization Strategy

To add a new parallel-safe tool:

```python
# Modify in run_agent.py:
_PARALLEL_SAFE_TOOLS = frozenset({
    # ... existing tools ...
    "your_new_read_only_tool",  # add a read-only tool
})

# Or add a new path-scoped tool:
_PATH_SCOPED_TOOLS = frozenset({
    # ... existing tools ...
    "your_file_tool",  # a tool that takes a path argument
})
```

## Related Pages

- [[model-tools-dispatch]] — Tool orchestration and dispatch (the upper-level control over parallel execution)
- [[tool-registry-architecture]] — Tool registration system and metadata management
- [[large-tool-result-handling]] — Handling large results produced by parallel tools

## Related Files

- `agent/tool_dispatch_helpers.py:103` — `_should_parallelize_tool_batch()` concurrency-safety detection algorithm (extracted from `run_agent.py`)
- `agent/tool_dispatch_helpers.py:141-143` — `_is_mcp_tool_parallel_safe()` MCP tool parallel-exemption check
- `run_agent.py:209` — `_MAX_TOOL_WORKERS = 8` constant and parallel execution logic
- `tools/mcp_tool.py` — `is_mcp_tool_parallel_safe()` and `_parallel_safe_servers`
- `tools/registry.py` — Tool registration and metadata
</content>
