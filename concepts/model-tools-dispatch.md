---
title: Model Tools Tool Orchestration and Dispatch Architecture
created: 2026-04-08
updated: 2026-04-08
type: concept
tags: [architecture, module, component, tool, toolset]
sources: [model_tools.py, tools/registry.py, toolsets.py]
---

# Model Tools — Tool Orchestration and Dispatch Architecture

## Overview

Model Tools lives in `model_tools.py` (22KB / 577 lines) and is a **lightweight orchestration layer** on top of the Tool Registry. It is responsible for triggering tool discovery, filtering toolsets, handling the async bridge, and dispatching function calls.

Core philosophy: **model_tools.py no longer maintains its own data structures — all data comes from the Tool Registry.**

## Architecture Principles

### File Dependency Chain

```
tools/registry.py  (zero external dependencies — imported by all tool files)
       ↑
tools/*.py  (each file calls registry.register() at module level)
       ↑
model_tools.py  (imports registry + triggers _discover_tools())
       ↑
run_agent.py, cli.py, batch_runner.py, environments/
```

### Public API (Backward Compatible)

```python
# These API signatures are preserved from the original 2400-line version; downstream code uses them directly
get_tool_definitions(enabled, disabled, quiet) → list
handle_function_call(name, args, task_id, user_task) → str
TOOL_TO_TOOLSET_MAP: dict          # used by batch_runner.py
TOOLSET_REQUIREMENTS: dict         # used by cli.py, doctor.py
get_all_tool_names() → list
get_available_toolsets() → dict
check_tool_availability(quiet) → tuple
```

## Core Components

### 1. Async Bridge (_run_async)

This is the most important piece of infrastructure in model_tools.py — the **single source of truth for sync-to-async conversion**:

```python
def _run_async(coro):
    """
    Three execution paths:

    1. An event loop is already running (gateway/RL env)
       → spawn a dedicated thread + asyncio.run() to avoid conflicts

    2. Worker thread (the ThreadPoolExecutor used by delegate_task)
       → use a thread-level persistent loop (_get_worker_loop)
       → avoid sharing a loop with the main thread, while preventing GC from closing the loop

    3. Main thread (the normal CLI path)
       → use a global persistent loop (_get_tool_loop)
       → cached httpx/AsyncOpenAI clients stay bound to the active loop
    """
```

**Why not use asyncio.run()**: `asyncio.run()` creates a loop, runs the coroutine, and then **closes** the loop. But the cached httpx/AsyncOpenAI clients are still bound to the now-closed loop, triggering `RuntimeError: Event loop is closed` during GC.

### 2. Tool Discovery (_discover_tools)

```python
def _discover_tools():
    """Import all tool modules, triggering their registry.register() calls"""
    _modules = [
        "tools.web_tools",
        "tools.terminal_tool",
        "tools.file_tools",
        "tools.browser_tool",
        "tools.code_execution_tool",
        "tools.delegate_tool",
        # ... 20 tool modules
    ]
    for mod_name in _modules:
        try:
            importlib.import_module(mod_name)
        except Exception:
            pass  # An optional tool failing to import does not affect other tools

# Note: MCP tool discovery is NOT in the module list of _discover_tools();
# it is handled separately, outside _discover_tools() (around lines 173-177):
#   from tools.mcp_tool import discover_mcp_tools
#   discover_mcp_tools()
```

**Three-layer discovery mechanism**:
1. **Static import**: `_discover_tools()` imports a predefined module list
2. **MCP discovery**: dynamically discovers tools from external MCP servers
3. **Plugin discovery**: discovers tools from user/project/pip plugins

### 3. Fetching Tool Definitions (get_tool_definitions)

```python
def get_tool_definitions(enabled_toolsets, disabled_toolsets, quiet_mode):
    """
    1. Determine which tool names to include based on toolset filtering
    2. Request schemas from the registry (only return tools whose check_fn passes)
    3. Dynamically adjust the execute_code schema (list only available sandbox tools)
    4. Dynamically adjust the browser_navigate description (remove references when web tools are unavailable)
    5. Record _last_resolved_tool_names for downstream use
    """
```

**Key design — dynamic schema adjustment**:

```python
# Problem: the execute_code schema lists all possible sandbox tools.
# But if web_search's API key is not configured, the model sees "web_search available"
# and tries to call a tool that doesn't exist → hallucination

# Solution: rebuild the schema based on the actually available tools
if "execute_code" in available_tool_names:
    sandbox_enabled = SANDBOX_ALLOWED_TOOLS & available_tool_names
    dynamic_schema = build_execute_code_schema(sandbox_enabled)
```

The same pattern is applied to browser_navigate:

```python
# When web_search/web_extract are unavailable, remove the
# "prefer web_search or web_extract" reference from the browser_navigate description
if not {"web_search", "web_extract"} & available_tool_names:
    desc = desc.replace("For simple information retrieval, prefer web_search...", "")
```

### 4. Argument Type Coercion (coerce_tool_args)

```python
def coerce_tool_args(tool_name, args):
    """
    LLMs frequently return:
    - numbers as strings: "42" instead of 42
    - booleans as strings: "true" instead of true

    Compare against the JSON Schema and safely coerce types
    """
    # Supports: integer, number, boolean, union types [integer, string]
    # Safe: on conversion failure, keep the original value
```

### 5. Function Call Dispatch (handle_function_call)

```python
def handle_function_call(function_name, function_args, task_id, ...):
    """
    1. Argument type coercion (coerce_tool_args)
    2. Notify the read-loop tracker (reset the read_file consecutive-call counter)
    3. Intercept agent-level tools (todo, memory, session_search, delegate_task)
    4. Trigger the pre_tool_call plugin hook
    5. Dispatch to registry.dispatch()
    6. Trigger the post_tool_call plugin hook
    """
```

**Agent-level tool interception**:

```python
_AGENT_LOOP_TOOLS = {"todo", "memory", "session_search", "delegate_task"}

if function_name in _AGENT_LOOP_TOOLS:
    return json.dumps({"error": f"{function_name} must be handled by the agent loop"})
```

These tools require agent-level state (TodoStore, MemoryStore, etc.) and are handled directly in `run_agent.py`.

### 6. Backward-Compatibility Mapping

```python
_LEGACY_TOOLSET_MAP = {
    "web_tools": ["web_search", "web_extract"],
    "terminal_tools": ["terminal"],
    "browser_tools": ["browser_navigate", "browser_snapshot", ...],
    "rl_tools": ["rl_list_environments", "rl_select_environment", ...],
    # ...
}
```

Old toolset names (e.g., `"web_tools"`) are automatically mapped to the new lists of tool names.

## Design Advantages

### From 2400 Lines to 577 Lines

| Metric | Before Refactor | After Refactor |
|---|---|---|
| Lines of code | 2400+ | 577 |
| Data structures | several parallel dicts maintained | all delegated to the Registry |
| Availability checks | scattered across model_tools.py | centrally handled by the Registry |
| Async bridge | duplicated in multiple places | single _run_async() |
| Test difficulty | hard to mock | Registry is replaceable |

### Advantages of Dynamic Schema Adjustment

Traditional static schemas cause the model to see references to unavailable tools. Model Tools ensures, through **runtime dynamic adjustment**, that:
- execute_code lists only the currently available sandbox tools
- browser_navigate suggests preferring web tools only when they are available
- all cross-tool references are based on the actual availability state

## Relationships with Other Systems

- [[tool-registry-architecture]] — all data comes from the Registry
- [[toolsets-system]] — toolset resolution and validation go through toolsets.py
- [[large-tool-result-handling]] — execute_code schema dynamic adjustment
- [[mcp-and-plugins]] — MCP and plugin tools are integrated via the discovery mechanism
</content>
</invoke>
