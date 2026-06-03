---
title: Hook System Architecture
created: 2026-04-08
updated: 2026-05-27
type: concept
tags: [architecture, module, extensibility, mcp, plugins, dashboard-auth]
sources: [gateway/hooks.py, hermes_cli/plugins.py, model_tools.py, run_agent.py, gateway/platform_registry.py, hermes_cli/dashboard_auth/registry.py]
---

> **New hooks in v2026.5.7**:
>
> | Hook | Source | Purpose |
> |------|------|------|
> | **`transform_llm_output`** (#21235) | `run_agent.py:14279`, name at `hermes_cli/plugins.py:86` | reshape / filter the LLM output before it enters the conversation; context-window compression, content filtering |
> | **`env_enablement_fn`** (#21331) | at platform plugin registration | decides whether a platform is enabled in the current environment (based on env vars) |
> | **`cron_deliver_env_var`** (#21331) | at platform plugin registration | which env vars are needed before cron delivery |
>
> The latter two bring **plugin platforms** such as IRC, Teams, and Google Chat into a unified interface, no longer requiring if/elif in the core code.
>
> The **`register_platform`** API is at `hermes_cli/plugins.py:476` — the entry point for plugins to register a new messaging platform.
> The **`register_auxiliary_task`** API is at `hermes_cli/plugins.py:825` (2026-05-24, `e752c94`) — lets a plugin declare an independent auxiliary LLM task slot; the config→env bridge and picker pick it up automatically.
> **`register_tts_provider`** is at `hermes_cli/plugins.py:685` (2026-05-25) / **`register_transcription_provider`** is at `:723` (2026-05-25) — making TTS and STT providers pluggable (see [[voice-mode-architecture]]).
>
> **New hooks on 2026-05-27**:
>
> | Hook | Source | Purpose |
> |------|------|------|
> | **`register_dashboard_auth_provider`** | `hermes_cli/plugins.py:558` | register a dashboard OAuth provider; enabled when the dashboard binds to a non-loopback host without `--insecure` (see [[dashboard-auth-oauth-gate]]) |
> | **`standalone_sender_fn`** (`93e25ce`) | at platform plugin registration | lets a plugin implement a no-deps sender callable, so the cron scheduler can deliver messages without starting the gateway |
>
> Full table of provider registrations (8 register_* on PluginContext): image_gen `:540` / dashboard_auth `:558` / video_gen `:598` / web_search `:625` / browser `:653` / tts `:685` / transcription `:723` / auxiliary_task `:825`.

# Hook System Architecture

## Overview

Hermes Agent has two complementary extension systems:

| System            | Location              | Responsibility                          | Source size |
| ----------------- | --------------------- | --------------------------------------- | ----- |
| **Gateway Hooks** | gateway/hooks.py      | event-driven gateway hooks (startup/session/agent/command) | 170 lines |
| **Plugin System** | hermes_cli/plugins.py | plugin lifecycle hooks + tool registration + CLI command extension | 609 lines |

Core idea: **Hooks handle event notifications, Plugins handle feature extension — the two are complementary.**

## Architecture Principles

### Gateway Hooks — Event-Driven

Gateway Hooks is a **lightweight event system** that fires handlers at key points in the gateway lifecycle:

| Event | Trigger timing |
|---|---|
| `gateway:startup` | the gateway process starts |
| `session:start` | a new session is created (first message) |
| `session:end` | a session ends (the user runs /new or /reset) |
| `session:reset` | session reset completes |
| `agent:start` | the agent starts processing a message |
| `agent:step` | each round in the tool-call loop |
| `agent:end` | the agent finishes processing a message |
| `command:*` | any slash command executes (wildcard) |

### Plugin System — Feature Extension

The Plugin System lets plugins register **tools, hook callbacks, CLI subcommands**, and inject messages into the conversation.

**Three tiers of plugin sources**:
1. **User plugins** — `~/.hermes/plugins/<name>/`
2. **Project plugins** — `./.hermes/plugins/<name>/` (requires `HERMES_ENABLE_PROJECT_PLUGINS`)
3. **Pip plugins** — installed via the `hermes_agent.plugins` entry-point group

## Core Components

### Gateway Hooks

#### HookRegistry

```python
class HookRegistry:
    def __init__(self):
        self._handlers: Dict[str, List[Callable]] = {}  # event_type → handlers
        self._loaded_hooks: List[dict] = []             # metadata

    def discover_and_load(self):
        """
        1. Register built-in hooks (boot-md)
        2. Scan the ~/.hermes/hooks/ directory
        3. Each hook directory needs:
           - HOOK.yaml (name, description, events)
           - handler.py (async def handle(event_type, context))
        4. Dynamically load the handler.py module
        5. Register each declared event
        """
```

#### Event Emission

```python
async def emit(self, event_type, context=None):
    """
    Fire all registered handlers:
    1. Exact match: handlers["agent:start"]
    2. Wildcard match: handlers["command:*"] matches "command:reset"
    3. Supports both synchronous and asynchronous handlers
    4. Errors are caught, never blocking the main flow
    """
```

#### Built-in Hook: boot-md

```python
# gateway/builtin_hooks/boot_md.py
# Runs ~/.hermes/BOOT.md when the gateway starts
# Lets the user inject custom initialization instructions at gateway startup
```

#### Hook Directory Structure

```
~/.hermes/hooks/
  notify-on-start/
    HOOK.yaml          # name: notify-on-start
                       # events: [agent:start]
    handler.py         # async def handle(event_type, context):
                       #     ...
```

### Plugin System

#### PluginContext — The Plugin's API Surface

```python
class PluginContext:
    """A facade provided to plugins, allowing registration of tools, hooks, and CLI commands"""
    
    def register_tool(name, toolset, schema, handler, ...):
        """Register a tool with the global registry"""
    
    def inject_message(content, role="user"):
        """
        Inject a message into the active conversation:
        - Agent idle → enqueue as the next input
        - Agent running → interrupt and inject
        """
    
    def register_cli_command(name, help, setup_fn, handler_fn):
        """Register a CLI subcommand (e.g. hermes honcho ...)"""
    
    def register_hook(hook_name, callback):
        """Register a lifecycle hook callback"""
```

##### PluginContext Extension Facade

| Facade | Purpose |
|---|---|
| `register_tool(..., override=True)` | `override=True` can replace an existing built-in tool |
| `ctx.llm` | property, returns `agent.plugin_llm.PluginLlm`, for the plugin to make all LLM calls owned by the host |
| `ctx.register_web_search_provider()` | register a web search/extract/crawl provider |
| `ctx.register_browser_provider()` | register a cloud browser provider |

#### PluginManager

```python
class PluginManager:
    def discover_and_load(self):
        """
        1. Scan user plugins (~/.hermes/plugins/)
        2. Scan project plugins (./.hermes/plugins/, optional)
        3. Scan pip entry-points
        4. Load each plugin's register(ctx)
        5. Skip plugins disabled in config
        """
```

#### Plugin Structure

```
~/.hermes/plugins/my-plugin/
  plugin.yaml          # name, version, description
                       # requires_env: [MY_API_KEY]
                       # provides_tools: [my_tool]
                       # provides_hooks: [pre_tool_call]
  __init__.py          # def register(ctx):
                       #     ctx.register_tool(...)
                       #     ctx.register_hook(...)
```

#### Lifecycle Hooks (v0.13.0+)

`hermes_cli/plugins.py:128 VALID_HOOKS`:

The complete `VALID_HOOKS` set (`hermes_cli/plugins.py:128-168`, v0.13.0):

```python
# hermes_cli/plugins.py:128-168 — as of v0.13.0
VALID_HOOKS = {
    "pre_tool_call",            # before a tool call; can {"action": "block", "message": ...}
    "post_tool_call",           # after a tool call
    "transform_terminal_output",# pre-filter terminal output
    "transform_tool_result",    # transform a tool result
    "transform_llm_output",     # ★ v0.13.0: last gate before the LLM reply lands; first non-None string wins
    "pre_llm_call",             # before an LLM call
    "post_llm_call",            # after an LLM call
    "pre_api_request",          # before an API request
    "post_api_request",         # after an API request
    "on_session_start",         # session start
    "on_session_end",           # session end
    "on_session_finalize",      # finalize (flush to disk)
    "on_session_reset",         # /reset
    "subagent_stop",            # delegate / MoA sub-agent stop
    "pre_gateway_dispatch",     # preprocess inbound gateway message (can skip / rewrite / allow)
    "pre_approval_request",     # before the dangerous-command approval pops up
    "post_approval_response",   # after the approval choice (once/session/always/deny/timeout)
}
```

#### `transform_llm_output` (new hook in v0.13.0)

Signature:

```python
def transform_llm_output(text: str, **ctx) -> Optional[str]:
    """Return a string to replace the response, or None / "" to pass through.
    First non-None string from any plugin wins."""
```

Dispatch point: `run_agent.py:15510-15529`. Exceptions are caught and do not break the turn. Uses: vocabulary / personality transformation, content filtering, context-window reducer.

#### Hook Invocation

```python
def invoke_hook(self, hook_name, **kwargs):
    """
    Invoke all registered callbacks:
    1. Each callback has its own try/except (errors don't propagate)
    2. Collect non-None return values
    3. For pre_llm_call, can return context to inject into the user message
    
    Important: context is injected into the user message rather than the system prompt
    → keeps the system prompt unchanged → cache hit
    → the injected content is transient, not persisted to the session DB
    """
```

#### Hook Invocation Points

`model_tools.py` invokes plugin hooks inside `handle_function_call()`:

```python
def handle_function_call(function_name, function_args, ...):
    # pre_tool_call hook
    invoke_hook("pre_tool_call", tool_name=..., args=...)
    
    result = registry.dispatch(function_name, function_args, ...)
    
    # post_tool_call hook
    invoke_hook("post_tool_call", tool_name=..., args=..., result=...)
    
    return result
```

#### pre_tool_call Blocking Tool Execution (2026-04-13)

The `pre_tool_call` hook can now **block tool execution**. A plugin returns:

```python
def my_pre_tool_call(tool_name, args):
    if tool_name == "terminal" and "rm -rf" in args.get("command", ""):
        return {"action": "block", "message": "Destructive commands disabled by policy"}
```

The framework collects all plugins' return values in `get_pre_tool_call_block_message()` (`hermes_cli/plugins.py:658`), and the **first** `{"action": "block", "message": ...}` takes effect:
- the tool skips execution (does not enter `registry.dispatch`)
- the `message` is returned to the model as the tool result, and the model adjusts its next step accordingly
- all side effects are skipped: counter reset, checkpoints, callbacks, and the read-loop tracker are all not triggered

**Both execution paths are covered**:
- `handle_function_call()` (`model_tools.py:429`)
- `run_agent.py _invoke_tool` (both the sequential and concurrent paths)

To avoid double-firing, `handle_function_call()` supports `skip_pre_tool_call_hook=True`: when `run_agent.py` has already checked at the outer layer, it passes this flag when calling `handle_function_call` to skip the second check.

#### Thread-Level Tool Whitelist (2026-05-13)

`hermes_cli/plugins.py` adds `set_thread_tool_whitelist` / `clear_thread_tool_whitelist`. Once set on the current thread, `get_pre_tool_call_block_message()` restricts so that only whitelisted tools may pass, and non-whitelisted tools are blocked with a configurable deny message. This reuses the per-thread pattern of `set_approval_callback` (`tools/terminal_tool.py`). A typical use: `_spawn_background_review` rejects non-memory/non-skill tools at runtime while still inheriting the parent agent's full tools schema to keep prefix-cache consistency.

**Typical uses**:
- Security policy (block dangerous commands)
- Quota / rate limiting
- Whitelist mode (allow only certain tools)
- Approval flow (allowed only after manual confirmation)

## Design Superiority

### Gateway Hooks vs Plugin System

| Dimension | Gateway Hooks | Plugin System |
|---|---|---|
| Scope | Gateway mode only | CLI + Gateway |
| Registration | directory scan (HOOK.yaml) | directory/entry-point scan (plugin.yaml) |
| Capabilities | event notification | tool registration + hooks + CLI commands + message injection |
| Complexity | lightweight (170 lines) | full (609 lines) |
| Use cases | startup notifications, auditing, monitoring | extend tools, custom behavior, third-party integration |

### Error Isolation

```python
# both systems adopt an "errors don't propagate" design
try:
    result = fn(event_type, context)
except Exception as e:
    print(f"[hooks] Error in handler: {e}")  # log only, don't block
```

**Design philosophy**: errors in the extension systems should not affect the core agent flow.

### Cache-Friendly Design for Context Injection

The context returned by plugin hooks is injected into the **user message** rather than the system prompt:

```
system prompt (cache hit ✓)
  ├── identity definition (unchanged)
  ├── platform hints (unchanged)
  └── skills index (unchanged)

user message (different each turn)
  ├── the user's original input
  └── [injected context]  ← content returned by hooks
```

This ensures that the system prompt's prompt cache is not invalidated by dynamically injected content.

## Configuration and Operations

### Disabling Plugins

```yaml
# config.yaml
plugins:
  disabled: ["some-plugin", "another-plugin"]
```

### Project Plugins

```bash
export HERMES_ENABLE_PROJECT_PLUGINS=true
```

### Installing Pip Plugins

```bash
# the plugin package declares in pyproject.toml:
# [project.entry-points."hermes_agent.plugins"]
# my-plugin = "my_plugin:register"

pip install hermes-agent-my-plugin
```

## New PluginContext APIs (v0.10.0, 2026-04-16)

### `register_command()` — Plugin Slash Commands

Previously, the dispatch code in `cli.py` and `gateway/run.py` already called `get_plugin_command_handler()`, but the registration side had never been implemented. v0.10.0 completed this chain:

```python
def register(ctx):
    ctx.register_command(
        name="deploy",
        description="Deploy the current project",
        handler=my_deploy_handler,
    )
```

- Name normalization + conflict detection against built-in commands
- Registered commands automatically appear in the Telegram bot menu and CLI autocompletion
- `/plugins` shows the number of commands registered by each plugin

### `dispatch_tool()` — Plugin Tool Dispatch

A plugin's slash-command handler can dispatch a tool call through the registry, automatically injecting the parent agent context:

```python
async def my_handler(ctx, args):
    result = ctx.dispatch_tool("delegate_task", {
        "task": "refactor auth module",
        "instructions": "..."
    })
```

- CLI mode: lazily resolves the parent agent from `_cli_ref`
- Gateway mode: no `_cli_ref`, the tool degrades gracefully
- Use case: plugin commands such as `/deliver` and `/fanout` spawn child agents via `delegate_task`

### Shell Hooks (v2026.4.18+)

The implementation is at `agent/shell_hooks.py` (831 lines) + `hermes_cli/hooks.py` (385 lines). Hook callbacks are no longer limited to Python — users can declare shell scripts as hooks in `config.yaml`:

```yaml
hooks:
  pre_tool_call:
    - command: /path/to/my-hook.sh
  subagent_stop:
    - command: /path/to/audit.sh
```

The script receives a JSON event on stdin (tool_name/args, etc.) and returns a JSON decision on stdout (can block the tool call, inject context).

**Key design**:
- Registers a closure on `PluginManager._hooks`, with zero changes to the `invoke_hook()` call sites
- `subprocess.run(shell=False)` + `shlex.split` — no shell injection
- On first use, asks the user for consent per `(event, command)` pair, stored in an allowlist JSON
- Bypassed via `--accept-hooks` / `HERMES_ACCEPT_HOOKS=1` / `hooks_auto_accept`
- `hermes hooks list/test/revoke/doctor` CLI subcommands
- Claude Code-compatible response format (can reuse hook scripts from the Claude Code ecosystem)
- Adds the `subagent_stop` event (fired when a `delegate_task` sub-agent exits)

### Native Plugin Slash Commands Across Platforms (v2026.4.18+)

Plugin slash commands registered via `register_command()` are now natively surfaced on each gateway platform:

- Discord native slash command picker
- Telegram BotCommand menu
- Slack `/hermes` subcommand mapping

There's no need to write the plugin API separately for each platform. `register_command()` adds an optional `args_hint` parameter; a plugin can declare its argument structure, and Discord automatically generates an argument picker.

#### Decision-Type command Hooks

The `command:<name>` gateway hook is upgraded to **decision-type**, collecting return values via `HookRegistry.emit_collect()`:

```python
def my_command_hook(event_type, context):
    if context["command"] == "deploy" and not user_has_permission(context["user"]):
        return {"decision": "deny", "message": "Permission denied"}
```

Decision types: `deny` / `handled` / `rewrite` / `allow`, intercepting before core processing. Backward compatible — fire-and-forget telemetry hooks still go through `emit()`.

### v0.12.0+ — `ctx.llm`: Plugins Call the Host Model Directly (5aa755e)

Adds the `PluginContext.llm` property (`hermes_cli/plugins.py:299-313`), so a plugin can run chat / structured completion directly with the host agent's active model + authentication, **without bringing its own provider key**:

```python
def register(ctx):
    def my_handler(event_type, context):
        reply = ctx.llm.chat(
            messages=[{"role": "user", "content": "summarize this"}],
            # optional: override model/agent_id/auth under plugins.entries.<plugin_id>.llm.*
        )
```

**Implementation points** (`agent/plugin_llm.PluginLlm`):

- Lazy construction: `PluginLlm(plugin_id=manifest.key or manifest.name)` is instantiated only when `ctx.llm` is accessed
- **Fail-closed override**: defaults to the host's current model; if a plugin wants to change model / agent_id / auth profile, the user must **explicitly enable** it in the `plugins.entries.<plugin_id>.llm.*` config for it to take effect — preventing a malicious plugin from quietly swapping keys and shifting the bill onto the user
- Shares the host's auxiliary client / credential pool, hitting the same prompt cache boundary

Good for dashboard plugins (such as hermes-achievements) that need a short classification/summary, sparing the plugin from writing its own provider adapter.

### Dashboard Plugin System

Plugins can add custom tabs to the Web Dashboard:

```
~/.hermes/plugins/<name>/dashboard/
  manifest.json     # name, label, icon, tab config, entry point
  dist/index.js     # prebuilt JS bundle (IIFE, using the SDK global variable)
  plugin_api.py     # optional FastAPI routes, mounted at /api/plugins/<name>/
```

- `GET /api/dashboard/plugins` — returns the list of discovered plugin manifests
- `GET /api/dashboard/plugins/rescan` — force a rescan
- `GET /dashboard-plugins/<name>/<path>` — serves static assets (with path-traversal protection)
- Supports optional automatic mounting of backend API routes

Also adds a **Dashboard theme system** with live switching.

## v2026.5.x Plugin Enhancements

`hermes_cli/plugins.py`'s `VALID_HOOKS` adds four hooks:

| Hook | Timing |
|---|---|
| `transform_llm_output` | rewrite the LLM output |
| `pre_gateway_dispatch` | before the gateway dispatches a message |
| `pre_approval_request` | before a dangerous-operation approval request |
| `post_approval_response` | after the approval response |

Other new capabilities:

- **`ctx.llm`** — `PluginContext`'s `llm` attribute lazily builds the facade in `agent/plugin_llm.py` (1046 lines), providing `complete` / `complete_structured` and their async versions, so a plugin can initiate LLM calls directly; provider/model override is gated by trust.
- **Tool override**: `register_tool(..., override=True)` can replace a built-in tool (closes #11049).
- **Provider registration facades**: `ctx.register_web_search_provider()` (see [[web-tools-architecture]]), `ctx.register_video_gen_provider()`, `ctx.register_platform()` (see [[messaging-gateway-architecture]]). Model providers also exist as plugins (`kind: model-provider`, see [[smart-model-routing]]).
- **Bundled observability plugin**: `plugins/observability/langfuse/` reports traces via the `pre/post_api_request`, `pre/post_llm_call`, and `pre/post_tool_call` hooks.

### `ctx.register_auxiliary_task()` (2026-05-24, `e752c94`)

`hermes_cli/plugins.py:703-784 PluginContext.register_auxiliary_task(key, *, display_name, description, defaults=None)` — the entry point for a plugin to declare an independent auxiliary LLM task slot, with no need to touch the core `_AUX_TASKS` / the env-bridging dict in `gateway/run.py`.

```python
def register(ctx):
    ctx.register_auxiliary_task(
        key="memory_retain_filter",
        display_name="Memory retain filter",
        description="hindsight pre-retain dedup/extract",
        defaults={"provider": "auto", "timeout": 30},
    )
```

Once registered, the task:

1. **Appears in the `hermes model → Configure auxiliary models` picker**, on par with the 8 built-in tasks (vision / compression / web_extract / approval / mcp / title_generation / skills_hub / curator).
2. **The config.yaml `auxiliary.<key>` block is automatically bridged to the environment variables** `AUXILIARY_<KEY_UPPER>_{PROVIDER,MODEL,BASE_URL,API_KEY}`, aggregated and written in a loop at gateway startup via `gateway/run.py:791-792 get_plugin_auxiliary_tasks()` (`gateway/run.py:780-820`).
3. **The defaults dict is merged with the loaded config**, with unspecified fields falling back to defaults (provider="auto", model="", base_url="", api_key="", timeout=60); the plugin's own extra fields (`extra_body` / `download_timeout` / custom) are **kept untouched**, and the schema belongs to the plugin.

Validation:

- `key` must be snake_case, alphanumeric-and-underscore only, and a non-empty string.
- **Shadowing a built-in task key is forbidden** (lazy import of `_BUILTIN_AUX_TASKS` breaks the cycle); on conflict, a `ValueError` directs you to use a plugin-namespaced name (e.g. `langfuse_classifier`).
- On a cross-plugin name collision, a `ValueError` (compared by plugin name).

From now on, memory / context plugins that want to add an auxiliary LLM for hindsight pre-retain dedup or a retrieval re-ranker can be fully self-contained.

## Relationship with Other Systems

- [[tool-registry-architecture]] — plugins register tools via registry.register()
- [[mcp-and-plugins]] — MCP is another tool-discovery mechanism, complementary to the plugin system
- [[messaging-gateway-architecture]] — Gateway Hooks fire across the gateway lifecycle
- [[model-tools-dispatch]] — the pre/post_tool_call hooks are invoked in handle_function_call
