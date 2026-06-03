---
title: MCP Integration and Plugin System
created: 2026-04-07
updated: 2026-05-31
type: concept
tags: [architecture, mcp, plugins, extensibility, mcp-catalog, mcp-pgid, mcp-startup]
sources: [tools/mcp_tool.py, tools/mcp_oauth.py, tools/mcp_oauth_manager.py, hermes_cli/plugins.py, hermes_cli/mcp_catalog.py, hermes_cli/mcp_picker.py, hermes_cli/mcp_config.py, hermes_cli/mcp_startup.py, optional-mcps/]
---

> **2026-05-29 increment (hermes-agent `689ef5e2`)**:
>
> - **MCP mTLS client certificate** (HTTP + SSE, #33721 / `87e5b2fae`) — `tools/mcp_tool.py:573-625` adds `_resolve_client_cert(server_name, config)`, accepting three forms: a single PEM string (cert + key combined), a `[cert, key]` list, or a `(cert, key, password)` triple; it also supports the separate `client_cert + client_key` form. Accompanied by `tests/tools/test_mcp_client_cert.py` and `website/docs/reference/mcp-config-reference.md`.
> - **Progressive tool disclosure extended to MCP / plugin tools** (`feat(tools): progressive tool disclosure for MCP and plugin tools`, `369075dc9`) — adds `tools/tool_search.py`; integrated by `agent/tool_executor.py` / `hermes_cli/config.py` / `model_tools.py`. MCP and plugin tools are no longer injected wholesale into the system prompt all at once, but disclosed on demand via search; and converged within the scope of the session's toolsets (`fix(tool-search): scope bridge catalog + dispatch to the session's toolsets`, `7427b9d58`).
> - **MCP connection-side fixes**: resolve bare `npx`/`npm`/`node` to `/usr/local/bin` (`e7c99651f`), no longer falsely report OAuth success when no token was obtained (`27a2c4f36` #34807), the `CancelledError` isinstance check relaxed to `BaseException` (`9f5afc763`).
>
> See [[2026-05-29-update#4-mcp-mtls-客户端证书--解析与-oauth-修复]] for details.
>
> **v2026.5.7 MCP upgrades**:
>
> - **SSE transport** support (salvage #19135, #21227) — `tools/mcp_tool.py:34` `transport: sse` config; line 199-204 SSE client loading logic; line 1301 `# SSE transport (for MCP servers that implement the SSE transport protocol`.
> - **OAuth auth forward** + longer SSE `sse_read_timeout` raised (#21323).
> - **Stale-pipe retry**: a transport failure is treated as session-expired and reconnected (#21289).
> - **Image tool result** goes through the MEDIA tag instead of being discarded (#21328).
> - **Periodic keepalive** to `_wait_for_lifecycle_event` (#20209) — keeps the connection alive during long-cycle lifecycle waits.
> - **Fix #21204**: `mcp add --command` independent argparse dest — previously it would silently launch chat instead of registering the server.
> - **Fix #21347**: utility stubs gated by the server-announced capability (avoids exposing undeclared capabilities).
>
> **New plugin-system hooks** (v2026.5.7+):
>
> - **`transform_llm_output`** (#21235) — reshape / filter LLM output before it enters the conversation. Source `run_agent.py:14279`, name in `hermes_cli/plugins.py:86`.
> - **`env_enablement_fn`** + **`cron_deliver_env_var`** (#21331) — unified hooks for platform plugins, used by IRC / Teams / Google Chat.

# MCP Integration and Plugin System

## Design Principles

Hermes achieves extensibility through **MCP (Model Context Protocol)** and a **plugin system**, allowing connection to external tools and custom behaviors.

## MCP v0.13.0 Upgrades

| Improvement | Description |
|------|------|
| **SSE transport + OAuth forwarding** | SSE transport integrates OAuth header forwarding (`#21227`) |
| **Stale-pipe retries** | Auto-retry when a long-lived pipe goes dead (`#21323`) |
| **Image result → MEDIA tag** | image results are no longer discarded, but converted to a `MEDIA:` tag for the gateway to extract and deliver natively (`#21289`) |
| **Long-lived lifecycle keepalive** | keepalive during long-running tool waits prevents the connection from breaking on idle (`#21328`) |
| **Stop retrying initial auth failures** | the first auth failure is not retried infinitely (`1247ff2dc`, v0.13.0 post-release) |

## MCP Integration

```python
# tools/mcp_tool.py (~2176 lines)

class MCPServerTask:
    """MCP server task"""
    
    def __init__(self, config: dict):
        self.servers = {}
        self.tools = {}
    
    async def connect_server(self, name: str, config: dict):
        """Connect to an MCP server"""
        transport = config.get("transport", "stdio")
        
        if transport == "stdio":
            process = await asyncio.create_subprocess_exec(
                *config["command"],
                stdin=asyncio.subprocess.PIPE,
                stdout=asyncio.subprocess.PIPE,
            )
            self.servers[name] = {
                "process": process,
                "transport": transport,
            }
        elif transport == "http":
            self.servers[name] = {
                "url": config["url"],
                "transport": transport,
            }
        elif transport == "sse":              # v0.13.0
            # mcp.client.sse.sse_client, MCP servers speaking the SSE protocol
            # goes through mcp_tool.py:201 from mcp.client.sse import sse_client
            self.servers[name] = {
                "url": config["url"],
                "transport": transport,
            }
        
        # Fetch the server's tools
        tools = await self._list_tools(name)
        for tool in tools:
            self.tools[f"{name}:{tool['name']}"] = tool
    
    async def call_tool(self, tool_name: str, args: dict) -> dict:
        """Call an MCP tool"""
        server_name, tool_name = tool_name.split(":", 1)
        server = self.servers[server_name]
        
        if server["transport"] == "stdio":
            return await self._call_stdio_tool(server, tool_name, args)
        elif server["transport"] == "http":
            return await self._call_http_tool(server, tool_name, args)
```

### Parallel Tool Call opt-in

Each MCP server can configure a `supports_parallel_tool_calls` flag (`tools/mcp_tool.py:3219`). When set to `true`, that server's tools **may participate in parallel execution** within a batch tool call; opt-in servers are registered in the `_parallel_safe_servers` set, queried by `is_mcp_tool_parallel_safe()` during parallel-safety detection. The default is `false` (conservatively serial). See [[parallel-tool-execution]].

### MCP OAuth Support

```python
# tools/mcp_oauth.py

async def authenticate_mcp_server(server_config: dict) -> dict:
    """MCP server OAuth authentication"""
    auth_type = server_config.get("auth", {}).get("type")
    
    if auth_type == "oauth":
        # Implement the OAuth flow
        auth_url = server_config["auth"]["url"]
        client_id = server_config["auth"]["client_id"]
        # ...
        return {"access_token": token, "expires_at": expires}
    
    elif auth_type == "api_key":
        return {"api_key": server_config["auth"]["api_key"]}
    
    return {}
```

### v0.13.0 MCP Upgrades

| Improvement | Impact |
|---|---|
| **SSE Transport** | `transport: sse` goes through the Server-Sent Events protocol via `mcp.client.sse.sse_client` (`tools/mcp_tool.py:201`) |
| **OAuth forwarding** | OAuth tokens forwarded across child servers, unified auth across multi-layer MCP servers |
| **Stale-pipe retry** | a dropped connection of a long-running stdio MCP server can auto-reconnect |
| **Image results → MEDIA tag** | image returned by an MCP tool now enters the conversation as a `<MEDIA>` form (previously silently dropped) |
| **Keepalive on long-lived lifecycle waits** | long init / shutdown won't be killed by the idle timeout |
| **TOCTOU fix** | `mcp_oauth.py` closes the check-then-use window (v0.13.0 security wave, see [[security-defense-system]]) |

### v0.14.0 MCP stdio SDK Missing Diagnostic (2026-05-23, `5acaeba`, #31450)

`tools/mcp_tool.py:+9 lines` — when the stdio MCP SDK (`mcp.client.stdio`) is missing, calling `_run_stdio` raises `ImportError` with install guidance ("pip install mcp"), instead of raising `NameError: name '_stdio_client' is not defined` (cause: the try/except ImportError silently swallowed the import, leaving the names unbound in module scope). Aligned with the `_MCP_HTTP_AVAILABLE` gate that `_run_http` already had.

## Plugin System

```python
# hermes_cli/plugins.py

class Plugin:
    """Plugin base class"""
    
    name: str = ""
    version: str = "1.0.0"
    description: str = ""
    
    def on_load(self):
        """Called when the plugin loads"""
        pass
    
    def on_unload(self):
        """Called when the plugin unloads"""
        pass

# Hook system
_HOOKS = {
    "on_session_start": [],
    "pre_llm_call": [],
    "post_llm_call": [],
    "on_tool_call": [],
    "on_session_end": [],
}

def register_hook(hook_name: str, callback: callable):
    """Register a hook callback"""
    if hook_name in _HOOKS:
        _HOOKS[hook_name].append(callback)

def invoke_hook(hook_name: str, **kwargs) -> list:
    """Invoke a hook"""
    results = []
    for callback in _HOOKS.get(hook_name, []):
        try:
            result = callback(**kwargs)
            results.append(result)
        except Exception as e:
            logger.warning(f"Hook {hook_name} failed: {e}")
    return results
```

### Memory Plugin

```python
# plugins/memory/__init__.py

class MemoryPlugin(Plugin):
    """Memory plugin (Honcho integration)"""
    
    name = "honcho-memory"
    
    def on_session_start(self, session_id: str, **kwargs):
        """Warm the cache when the session starts"""
        self._warm_cache(session_id)
    
    def pre_llm_call(self, user_message: str, **kwargs):
        """Inject context before the LLM call"""
        context = self._fetch_context(user_message)
        return {"context": context}
    
    def on_session_end(self, messages: list, **kwargs):
        """Persist when the session ends"""
        self._persist_session(messages)
```

### PluginContext Extension Facades

`PluginContext` provides plugins with a set of extension facades (`hermes_cli/plugins.py`):

| Facade | Location | Purpose |
|---|---|---|
| `ctx.register_tool(..., override=True)` | plugins.py:328 | passing `override=True` can replace an existing built-in tool |
| `ctx.llm` | plugins.py:298 | property, returns `agent.plugin_llm.PluginLlm`, for plugins to make host-owned LLM calls |
| `ctx.register_web_search_provider()` | plugins.py:585 | register a web search/extract/crawl provider |
| `ctx.register_browser_provider()` | plugins.py:613 | register a cloud browser provider |

## Plugin CLI

```bash
# Plugin management
hermes plugins list           # list installed plugins
hermes plugins install <name> # install a plugin
hermes plugins remove <name>  # remove a plugin
hermes plugins update <name>  # update a plugin
```

## v0.12.0 Built-in Plugin Roster

Added/expanded in the `/tmp/hermes-agent/plugins/` directory:

| Plugin | Path | Description |
|------|------|------|
| `spotify` | `plugins/spotify/` | 7 native tools (play / search / queue / playlists / devices) + PKCE OAuth + interactive setup wizard, toggleable in `hermes tools` |
| `google_meet` | `plugins/google_meet/` | join meetings, transcribe, speak, follow up; OpenAI realtime transport + Node bot server, full pipeline bundled |
| `observability/langfuse` | `plugins/observability/langfuse/` | Langfuse observability bundled |
| `hermes-achievements` | `plugins/hermes-achievements/` | scans all session history to output "achievements" |
| `kanban` | `plugins/kanban/` | Kanban plugin + per-platform home-channel notification toggle (v0.12.0 #19864) |
| `image_gen` | `plugins/image_gen/` | image generation |
| `context_engine` | `plugins/context_engine/` | Context Engine as a plugin |
| `memory` | `plugins/memory/` | Memory provider |
| `disk-cleanup` / `example-dashboard` / `strike-freedom-cockpit` | … | example/utility plugins |

Platform plugin directory `plugins/platforms/`:

- `irc/`: added in v2026.4.23, reference implementation
- `teams/`: added in v0.12.0 (**the 19th messaging platform**), injected via `register(ctx)` calling `ctx.register_platform(...)`, max message length 28KB

### New Hook Types (v0.12.0)

- `pre_gateway_dispatch` (#15050): plugins can intercept before the gateway dispatches
- `pre_approval_request` / `post_approval_response` (#16776): inject before/after approval requests
- `post_tool_call` gains a `duration_ms` field (#15429, inspired by Claude Code 2.1.119)

### Direct URL Installation

- Skills: `hermes skills install <https://...>` (#16323)
- NixOS module: `extraPackages` + declarative plugin installation (@alt-glitch, #15953/#17047)

## Configuration

```yaml
# ~/.hermes/config.yaml
mcp_servers:
  filesystem:
      command: ["npx", "-y", "@modelcontextprotocol/server-filesystem", "/root/work"]
      supports_parallel_tool_calls: true  # this server's tools can run in parallel
    github:
      command: ["npx", "-y", "@modelcontextprotocol/server-github"]
      env:
        GITHUB_PERSONAL_ACCESS_TOKEN: "${GITHUB_TOKEN}"

plugins:
  enabled:
    - honcho-memory
    - custom-plugin
```

## Superiority Analysis

### Comparison with Other Agent Frameworks

| Feature | Hermes | Cursor | Claude Code |
|------|--------|--------|-------------|
| MCP support | ✅ Complete | ✅ | ✅ |
| MCP OAuth | ✅ | ❌ | ✅ |
| Plugin system | ✅ Hook system | ❌ | ❌ |
| Custom tools | ✅ Registry | ❌ | ❌ |
| Plugin CLI | ✅ | N/A | N/A |

## MCP SSE Transport (v0.13.0+)

`tools/mcp_tool.py:5,35,52,203-208`: MCP servers now support three transports:

```yaml
# config.yaml
mcp:
  servers:
    my-sse-server:
      url: http://localhost:8000/sse
      transport: sse       # alternative to the default Streamable HTTP
```

- **SSE transport** configured with `transport: sse`
- **OAuth forwarding** for SSE: the OAuth flow of the MCP server backend can be forwarded directly
- **Stale-pipe retries**: auto-reconnect after the connection drops
- **Image result changed to a MEDIA tag** (previously dropped directly)
- **Lifecycle keepalive** for long-lived waits

## `transform_llm_output` Plugin lifecycle Hook (v0.13.0+)

`agent/conversation_loop.py:3936,3944` + `hermes_cli/plugins.py:136`: a new lifecycle hook that lets plugins reshape/filter LLM output **before it returns to the conversation**. Useful for context-window reducers and content filters:

```python
def register(ctx):
    @ctx.transform_llm_output
    def shrink_excess(output: str) -> str:
        # e.g.: cut off the part over 10KB, add a [truncated] marker
        return output[:10240] + "\n[...truncated]" if len(output) > 10240 else output
```

## Plugin `ctx.llm` + `tool_override` (v0.14.0+)

A plugin can **make an LLM call directly** via the active provider + credentials, without manual client wiring:

```python
def register(ctx):
    @ctx.register_tool("my_custom_search")
    async def search(query: str) -> str:
        # uses the same provider/model routing + credentials as the main agent
        return await ctx.llm.complete(f"Search: {query}", model="auto")
```

The **`tool_override=True`** flag lets a plugin **cleanly replace** a built-in tool's implementation, with the old implementation automatically stepping aside.

## Nous-Approved MCP Catalog (NEW 2026-05-26, feat #30870)

A curated MCP server catalog mirroring the `optional-skills/` pattern: **presence in `optional-mcps/` = approval**, no community tier, no trust signals. Entries are merged only via PR.

### Three-Entrypoint CLI (`hermes_cli/main.py:13023-13046`)

| Subcommand | Behavior |
|--------|------|
| `hermes mcp` / `hermes mcp picker` | interactive catalog picker (curses checklist) |
| `hermes mcp catalog` | plain-text listing, scriptable |
| `hermes mcp install <name>` | install a specified catalog entry |
| `hermes mcp configure <name>` | change tool selection after install (re-run the checklist) |
| `hermes mcp login <name>` | force OAuth re-auth |

Picker behavior (`hermes_cli/mcp_picker.py:160-228 _handle_row`):

- **not installed** → install (clone/bootstrap if needed, prompt for creds)
- **installed but off** → enable
- **installed and on** → menu (disable / uninstall / reinstall)

### Manifest Schema — `optional-mcps/<name>/manifest.yaml`

`hermes_cli/mcp_catalog.py:151-264 _parse_manifest()`, `manifest_version: 1`:

- `transport`: `stdio` (command/args + `${INSTALL_DIR}` substring substitution `mcp_catalog.py:427-435`) or `http` (url).
- `install`: optional `git_repo` clone + `bootstrap_commands` chain; npx/uvx-style zero-install servers can omit it.
- `auth`: `api_key` (prompted at install → `~/.hermes/.env`) / `oauth` (native MCP OAuth or third-party such as Google) / `none`.
- `tools.default_enabled`: optional pre-checked list; if not provided, everything is pre-checked at install and the user prunes.
- `post_install`: follow-up guidance text (e.g. OAuth restart prompt).

### Two Reference Entries in the Repo

- `optional-mcps/n8n/manifest.yaml` — the **stdio + api_key + git-bootstrap** path: clone `CyberSamuraiX/hermes-n8n-mcp` into a local venv, then launch via stdio.
- `optional-mcps/linear/manifest.yaml` — the **http + native MCP OAuth** path: URL `https://mcp.linear.app/mcp`, OAuth via PKCE + Dynamic Client Registration (no local install needed), with `mcp_oauth_manager` doing automatic discovery + token refresh.

### Design Principles and Constraints

- **Credentials always go through `~/.hermes/.env`** (`mcp_catalog.py:437-459 _prompt_env_vars`, line 14-15 comment citing the `.env-is-for-secrets` rule), never landing in a per-server env block — a unified credential store eases redaction / rotation.
- **The catalog never auto-updates** — only an explicit `hermes mcp install <name>` pulls a new manifest. Manifest changes must go through hermes-agent PR review.
- **Tool selection is finalized at install time**: probe server tools → curses checklist pre-check → write `mcp_servers.<name>.tools.include`. On probe failure, fall back to the manifest's `tools.default_enabled` or select-all + prompt `hermes mcp configure`.

### Three-Module Split (1901 new lines total)

| File | Lines | Responsibility |
|------|------|------|
| `hermes_cli/mcp_catalog.py` | 776 | manifest parsing, git/bootstrap install, tool probe, tool include writing, uninstall |
| `hermes_cli/mcp_picker.py` | 322 | curses interaction layer (`_Row` line 55 → `run_picker` line 274) |
| `hermes_cli/mcp_config.py` | 803 | entrypoint dispatch + the old `hermes mcp add/remove/list/enable/disable/configure/login` commands kept compatible |

Tests: 19 catalog tests + E2E install/uninstall round-trip.

## v0.15.1 Maintenance Window Increment (2026-05-31, hermes `eb3cf9750`)

### 1. stdio MCP descendants reaped via process-group signals (`a29d64e50`)

**Problem**:

- The MCP SDK starts stdio child processes with `start_new_session=True`: each direct child = its own session/pgroup leader (PGID == PID).
- If that direct child itself spawns a helper (e.g. a wrapper `openclaw mcp serve` internally starting `claude mcp serve`), the grandchild inherits the PGID (unless it `setsid`s itself).
- After the direct child exits, the grandchild reparents to `systemd --user` but **keeps the original PGID** — the old reaper tracked only the direct PID and so **cannot clean up the grandchild**, which lives forever under systemd.

**Fix** (`tools/mcp_tool.py`):

| Line | Content |
|---|---|
| `:2270-2281` | `_stdio_pgids: Dict[int, int] = {}  # pid -> pgid` — capture the PGID at spawn, stored separately from `_stdio_pids` (so even after the direct child exits and is removed from the active map, the PGID is retained) |
| `:3699-3700` | signals sent to the whole pgroup via `os.killpg(pgid, sig)` — grandchildren get them too |
| Windows | `_stdio_pgids` empty (`os.getpgid` is POSIX-only), falls back to the old PID path |

### 2. agent-capable startup no longer blocks MCP discovery (`0c6e133c0`)

`perf(cli): stop eager MCP discovery from blocking agent-capable startup`:

- New file **`hermes_cli/mcp_startup.py` (59 lines)** + 166 lines of tests.
- agent-capable startup paths like `hermes -z` / interactive / TUI originally synchronously awaited all MCP server discovery; with many / slow servers, cold start froze for several seconds.
- Changed to a background task: startup does not await, and on first need for an MCP tool if not yet ready it degrades gracefully (log warning + skip).

### 3. MCP OAuth reconnect poll changed to asyncio.sleep (`eb9bfd392`)

`fix(T5): replace time.sleep(0.25) with asyncio.sleep in MCP auth reconnect poll`:

- The OAuth re-auth reconnect polling used `time.sleep(0.25)`, **blocking the event loop** 250 ms × N times.
- Changed to `await asyncio.sleep(0.25)`, yielding the loop so other tasks (webhook, heartbeat) can run.

### 4. TUI startup not stuck on slow/dead MCP (`cbf851ae1`)

`perf(tui): stop slow/dead MCP servers from freezing TUI startup`. Same structure as §2: discovery made async + per-server timeout.

### 5. mcp_serve included in py-modules (`a57cc0008`)

`fix(packaging): include mcp_serve in py-modules so hermes mcp serve works on pip installs`:

- The top-level module `mcp_serve` was not in the explicit `py-modules` list in `pyproject.toml` → not packaged in the pip wheel → `hermes mcp serve` subcommand ImportError.
- Fix: add `mcp_serve` to `[tool.setuptools] py-modules`.

### 6. tool_output_limits no longer cached (`91a98d151`)

`fix: tool_output_limits re-reads config on every call (no caching)`:

- Previously read once at module level and cached into a frozenset/dict; a user changing config had no effect (even `hermes reload` only rebuilt the agent).
- Changed: read config on every call. The performance loss is negligible (dict lookup at the µs level), in exchange for config changes taking effect immediately.

---

## Related Pages

- [[tool-registry-architecture]] — plugins register tools via registry.register()
- [[hook-system-architecture]] — the plugin hook system complements the gateway event hooks, including the new hooks of v2026.4.30+ (`pre_gateway_dispatch`, `pre_approval_request` / `post_approval_response`, `transform_tool_result` / `transform_terminal_output`)
- [[model-tools-dispatch]] — MCP tools integrated into the orchestration layer via the discover mechanism
- [[messaging-gateway-architecture]] — `platform` kind plugin (IRC, Teams)
- [[security-defense-system]] — MCP tool results wrapped in `<untrusted_tool_result>` (the `mcp_*` prefix is in `_UNTRUSTED_TOOL_PREFIXES`)

## Related Files

- `tools/mcp_tool.py` — MCP server task (SSE transport: lines 5,35,52,203-208)
- `tools/mcp_oauth.py` — MCP OAuth
- `hermes_cli/plugins.py` — plugin system (transform_llm_output: line 136)
- `agent/conversation_loop.py` — transform_llm_output dispatch (lines 3936, 3944)
- `plugins/` — plugin directory
- `hermes_cli/mcp_catalog.py` — **NEW 2026-05-26** Catalog parsing and install (776 lines)
- `hermes_cli/mcp_picker.py` — **NEW 2026-05-26** Curses interactive picker (322 lines)
- `hermes_cli/mcp_config.py` — **NEW 2026-05-26** `hermes mcp ...` command dispatch (803 lines)
- `optional-mcps/n8n/manifest.yaml` — **NEW 2026-05-26** reference manifest (stdio + api_key + git-bootstrap)
- `optional-mcps/linear/manifest.yaml` — **NEW 2026-05-26** reference manifest (http + native MCP OAuth)
