---
title: Tool Registry Architecture
created: 2026-04-08
updated: 2026-05-17
type: concept
tags: [tool, toolset, tool-registry, architecture, component, lsp]
sources: [tools/registry.py, model_tools.py, 2026-05-15 incremental verification]
---

# Tool Registry — Tool Registration System Architecture

## Overview

The Tool Registry is the **central backbone** of the Hermes Agent tool system, located at `tools/registry.py` (roughly 589 lines). It implements a **declarative tool registration + centralized dispatch** design pattern, replacing the parallel data structures that were previously maintained in a scattered fashion across the older `model_tools.py`.

All tool files (`tools/*.py`) register themselves automatically via `registry.register()` at module import time, while `model_tools.py` is only responsible for querying the registry and triggering the discovery flow.

## Architectural Principles

### Import chain (cyclic-import safe)

```
tools/registry.py  (zero external dependencies — imported by all tool files)
       ↑
tools/*.py  (each file calls registry.register() at module level)
       ↑
model_tools.py  (imports registry + triggers _discover_tools())
       ↑
run_agent.py, cli.py, batch_runner.py
```

This design **completely avoids circular imports**: the registry imports no tool files, tool files only import the registry, and model_tools is the only module that imports both the registry and all the tools.

### Core data structures

```python
class ToolEntry:
    """Metadata for a single tool"""
    __slots__ = (
        "name", "toolset", "schema", "handler", "check_fn",
        "requires_env", "is_async", "description", "emoji",
        "max_result_size_chars", "dynamic_schema_overrides",
    )

class ToolRegistry:
    """Singleton registry collecting the schema + handler of all tools"""
    def __init__(self):
        self._tools: Dict[str, ToolEntry] = {}         # tool name → metadata
        self._toolset_checks: Dict[str, Callable] = {}  # toolset → check function
```

**Design highlight**: using `__slots__` reduces memory overhead (each ToolEntry saves roughly 40% memory), which is significant when registering 100+ tools.

### Automatic discovery of built-in tools (2026-04-14)

The older `model_tools.py` maintained a hardcoded list of tool imports, so adding a new tool required modifying two files at once. Now `tools/registry.py` provides `discover_builtin_tools()`, called by `model_tools.py` at startup:

```python
def discover_builtin_tools(tools_dir=None) -> List[str]:
    """Scan tools/*.py, importing all self-registering tool modules"""
    tools_path = Path(tools_dir) or Path(__file__).resolve().parent
    module_names = [
        f"tools.{path.stem}"
        for path in sorted(tools_path.glob("*.py"))
        if path.name not in {"__init__.py", "registry.py", "mcp_tool.py"}
        and _module_registers_tools(path)  # AST check
    ]
    # importlib.import_module() each one, triggering module-level registry.register()
```

**AST-level filtering**: `_module_registers_tools()` uses `ast.parse` to parse the module and will only import it if a `registry.register(...)` call is detected **at the module top level**. As a result:
- Ordinary tool files (`tools/terminal_tool.py`, etc.) are recognized and loaded
- Helper modules (which do not register tools at the top level) are skipped
- A `registry.register()` call inside a helper function will not be misjudged

**Exemption list**: `__init__.py`, `registry.py` itself, and `mcp_tool.py` (MCP tools are loaded dynamically on demand and do not go through this path).

**Simplified workflow for adding a new tool**: previously you had to change 3 places (the tool file + the `model_tools.py` import + the toolsets definition); now only two (the tool file + the toolsets definition), and auto-discovery picks up the new file automatically.

## Core Operations

### 1. Registration (register)

Each tool file registers automatically at import time:

```python
# In tools/terminal_tool.py
registry.register(
    name="terminal",
    toolset="terminal",
    schema={"name": "terminal", "description": "...", "parameters": {...}},
    handler=lambda args, **kw: terminal_tool(...),
    check_fn=lambda: True,           # availability check
    requires_env=[],                 # environment variable dependencies
    is_async=False,
)
```

- **Name-collision detection**: if a tool with the same name belongs to a different toolset, a warning is emitted and the entry is overwritten
- **check_fn caching**: only the first check_fn is recorded per toolset, avoiding duplicate checks

### 2. Availability check (get_definitions)

Returns a list of OpenAI-format tool schemas, including only tools that pass their check_fn:

```python
def get_definitions(self, tool_names: Set[str], quiet: bool = False) -> List[dict]:
    # Cache check_fn results — each toolset is checked only once
    check_results: Dict[Callable, bool] = {}
    for name in sorted(tool_names):
        entry = self._tools.get(name)
        if entry.check_fn:
            if entry.check_fn not in check_results:
                check_results[entry.check_fn] = bool(entry.check_fn())
            if not check_results[entry.check_fn]:
                continue  # skip unavailable tools
        result.append({"type": "function", "function": {**entry.schema, "name": entry.name}})
    return result
```

**Advantages**:
- **On-demand filtering**: only tools whose environment dependencies are satisfied are sent to the LLM, preventing the model from calling nonexistent tools
- **Check caching**: each toolset's check_fn runs only once, rather than once per tool
- **Quiet mode**: `quiet=True` suppresses debug logs, suitable for batch queries

### 3. Dispatch execution (dispatch)

```python
def dispatch(self, name: str, args: dict, **kwargs) -> str:
    entry = self._tools.get(name)
    if not entry:
        return json.dumps({"error": f"Unknown tool: {name}"})
    try:
        if entry.is_async:
            from model_tools import _run_async
            return _run_async(entry.handler(args, **kwargs))
        return entry.handler(args, **kwargs)
    except Exception as e:
        return json.dumps({"error": f"Tool execution failed: {type(e).__name__}: {e}"})
```

**Advantages**:
- **Unified error format**: all exceptions are caught and returned as `{"error": "..."}` JSON, ensuring the LLM can parse them
- **Async bridging**: automatically detects the `is_async` flag and bridges through `_run_async`, so callers need not worry about it
- **Safe failure for unknown tools**: returns a JSON error instead of raising an exception

### 4. Dynamic deregistration (deregister)

```python
def deregister(self, name: str) -> None:
    entry = self._tools.pop(name, None)
    # If the toolset has no other tools left, clean up the check_fn
    if entry.toolset in self._toolset_checks and not any(
        e.toolset == entry.toolset for e in self._tools.values()
    ):
        self._toolset_checks.pop(entry.toolset, None)
```

**Use case**: MCP dynamic tool discovery — when an MCP server sends `notifications/tools/list_changed`, the old tools must be nuked-and-repaved and re-registered.

### 5. Query helper methods

| Method | Purpose |
|---|---|
| `get_all_tool_names()` | Return all registered tool names (sorted) |
| `get_schema(name)` | Get the raw schema bypassing check_fn, used for token estimation |
| `get_toolset_for_tool(name)` | Query the toolset a tool belongs to |
| `get_emoji(name)` | Get the emoji corresponding to a tool |
| `get_tool_to_toolset_map()` | Return a `{tool_name: toolset_name}` mapping |
| `is_toolset_available(toolset)` | Check whether a toolset meets its requirements |
| `check_toolset_requirements()` | Return the availability status of all toolsets |
| `get_available_toolsets()` | Return toolset metadata (tool list, environment dependencies, etc.) |
| `check_tool_availability()` | Return the available/unavailable toolset classification |

## Design Advantages

### Comparison with the old architecture

| Dimension | Old approach (scattered in model_tools.py) | New approach (Tool Registry) |
|---|---|---|
| Data structure | Multiple dicts maintained in parallel | Single registry |
| Circular imports | Error-prone | Zero dependencies, import-safe |
| Extensibility | Adding a tool requires editing model_tools.py | Only need to call register() in the tool file |
| Dynamic discovery | Not supported | Supports deregister + re-registration |
| Testing | Hard to mock | Singleton is replaceable |
| Availability check | Scattered logic | Centralized caching |

### Single Responsibility Principle

- **Registry**: only handles registration, querying, and dispatch
- **Tool files**: only implement and register themselves
- **Model tools**: only handle discovery and routing
- **Run agent**: only handles the execution loop

Each module has clear responsibilities, and dependencies flow in a single direction.

## Configuration and Operations

### Adding a new tool

1. Implement the tool function in `tools/your_tool.py`
2. Call `registry.register(...)` at the end of the file
3. Add the toolset in `hermes_cli/toolsets.py`

> Note: it is **no longer necessary** to manually edit the import list in `model_tools.py`. `discover_builtin_tools()` scans `tools/*.py` at startup, and as long as there is a top-level `registry.register(...)` call, the module is imported automatically.

### Viewing registered tools

```python
from tools.registry import registry
print(registry.get_all_tool_names())
print(registry.get_tool_to_toolset_map())
```

### Viewing toolset availability

```python
print(registry.check_toolset_requirements())
# Output: {'terminal': True, 'web': False, 'browser': True, ...}
```

## LSP semantic diagnostics for write_file / patch (2026-05-15)

The post-write checks for `write_file` and `patch` no longer perform only syntax checking; they now connect to a **real language server** to obtain semantic diagnostics (type errors, undefined names, missing imports, project-level semantic issues) (commit `83b9389`, #24168).

### Layered post-write checks

The post-write checks in `tools/file_operations.py` are layered:

1. **In-process syntax check** (microsecond-level) — `_check_lint_delta()`, executed first.
2. **LSP semantic diagnostics** (third layer) — run only when the syntax is clean.

Diagnostics are run against a **baseline delta-filter** captured at the start of the write, so the model only sees errors introduced by its own edit. `fix(lsp)` (commit `1907152`, #25978) **remaps baseline diagnostics into the post-edit coordinate system** — pre-existing diagnostics below the edit point shift due to line-count changes, and the LSP layer builds a line-offset mapping from the pre/post content to align them.

### Git workspace gating

LSP is enabled only when a git workspace is detected: when the agent's cwd or the file being edited resides within a git worktree, LSP runs against that workspace; otherwise only the in-process syntax-check layer is retained. This avoids spawning daemon processes under a user's home-directory cwd (Telegram/Discord gateway chats). Any LSP failure path silently falls back to the pure-syntax result — a missing or unstable language server can never break a write.

### The agent/lsp/ module

The new module `agent/lsp/` is split into:

| File | Responsibility |
|---|---|
| `protocol.py` | Content-Length JSON-RPC framing + envelope helpers |
| `client.py` | Async `LSPClient` (spawn, initialize, didOpen/didChange, ContentModified retry, push/pull diagnostics storage) |
| `workspace.py` | Git worktree upward traversal + per-server NearestRoot resolver |
| `servers.py` | Registry of 26 language servers (extension matching, root resolution, spawn construction) |
| `install.py` | Auto-install distribution (npm/go/pip installs into `HERMES_HOME/lsp/bin/`) |
| `manager.py` | `LSPService` (per-(server_id, root) client registry, lazy spawn, broken-set, in-flight dedup, synchronous facade facing the tool layer) |
| `reporter.py` | `<diagnostics>` block formatting (severity-1 only, 20 entries per file) |
| `range_shift.py` | Baseline diagnostics coordinate remapping |
| `cli.py` | `hermes lsp {status,list,install,install-all,restart,which}` |

Roughly 26 language servers (pyright, gopls, rust-analyzer, typescript-language-server, clangd, bash-language-server, etc.) are wired in.

**Configuration**: the `lsp` section of `DEFAULT_CONFIG` — `enabled` (default true), `wait_mode`, `wait_timeout`, `install_strategy` (default `auto`), and per-server overrides (`disabled`, `command`, `env`, `initialization_options`).

## Relationship to Other Systems

- [[toolsets-system]] — The Registry organizes tools by toolset
- [[model-tools-dispatch]] — model_tools.py discovers tools through the Registry
- [[mcp-and-plugins]] — MCP uses deregister/register for dynamic tool discovery
- [[large-tool-result-handling]] — Dispatch results pass through unified error-format handling
- [[fuzzy-matching-engine]] — The 8-layer fuzzy matching engine used by the patch tool
- [[code-execution-sandbox]] — The execute_code sandbox tool
- [[agent-loop-and-prompt-assembly]] — Per-turn file-change validation footer (write_file/patch failure detection)

## Related Files

- `tools/registry.py` — Tool Registry central backbone
- `model_tools.py` — Tool discovery and routing
- `tools/file_operations.py` — write_file/patch + layered post-write checks
- `agent/lsp/` — LSP semantic diagnostics module (protocol/client/workspace/servers/install/manager/reporter/range_shift/cli)
