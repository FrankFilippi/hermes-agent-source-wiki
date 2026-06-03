---
title: Browser Tool Automation Architecture
created: 2026-04-08
updated: 2026-05-31
type: concept
tags: [tool, toolset, architecture, component, browser, cdp, vision-cap]
sources: [tools/browser_tool.py, tools/browser_supervisor.py, tools/browser_cdp_tool.py, hermes_cli/browser_connect.py]
---

# Browser Tool — Automation Architecture

## Overview

The Browser Tool lives in `tools/browser_tool.py` and provides **multi-backend browser automation**. All backends expose the same tool interface to the Agent (navigate / click / type / scroll / vision / console / pdf, etc.).

Core idea: **a text-based page representation built on the accessibility tree (ariaSnapshot)**, enabling an LLM Agent to operate web pages without vision capabilities.

## Key v0.14.0 Changes

### 1. `browser_console` 180× Performance Improvement

Source: the `_call_via_supervisor_cdp_ws()` path starting at `tools/browser_tool.py:2819`.

```python
# fast path: route through the supervisor's persistent CDP WS
```

Historically, each `browser_console` call rebuilt a DevTools session (connect / authenticate / target attach), with a per-call cost on the order of seconds. v0.14.0 introduced a **supervisor-maintained persistent CDP WS connection**; the agent shares the same socket throughout, taking a single `console` evaluate from seconds → milliseconds.

### 2. Chromium-Family Auto-Launch (CDP)

post-v0.14.0: `feat: auto-launch Chromium-family browser for CDP` (`hermes_cli/browser_connect.py`).

- Detects the system-installed Chromium / Chrome / Brave / Edge.
- Auto-starts a headed instance with an appropriate `--remote-debugging-port`.
- CDP `--user-data-dir` isolation avoids interlocking with the user's everyday browser.
- The Brave binary is also supported (`test(cli): cover Brave binary CDP launch detection`).

Effect: the user no longer has to first manually open a browser before letting hermes connect — `hermes` starts one itself.

### 3. SSRF Floor Enforcement

Part of the v0.13.0 security wave: the browser **denies cloud-metadata addresses by default** (`169.254.x.x`, `metadata.*`). Even if SSRF protection is wrongly turned off, this baseline is a floor that cannot be crossed.

## Architecture Rationale

### Multiple Backends

| Backend | Mode | Dependency | Cost |
|---|---|---|---|
| **Local Chromium / Lightpanda** | Default | `agent-browser` CLI | Zero cost |
| **Browser Use** | Cloud plugin | BROWSER_USE_API_KEY or Nous managed gateway | Pay-as-you-go |
| **Browserbase** | Cloud plugin | BROWSERBASE_API_KEY + BROWSERBASE_PROJECT_ID | Pay-as-you-go |
| **Firecrawl** | Cloud plugin | FIRECRAWL_API_KEY (available only with explicit config) | Pay-as-you-go |
| **Camofox** | Local anti-detection | CAMOFOX_URL environment variable | Self-hosted/paid |
| **CDP Override** | Direct connect | BROWSER_CDP_URL | Existing browser instance |

### Local Engines: Chrome and Lightpanda

Local mode can choose between two engines, controlled by `browser.engine` in `config.yaml` (or the `AGENT_BROWSER_ENGINE` environment variable), with valid values `auto`, `lightpanda`, `chrome` (`tools/browser_tool.py:675`):

- **`auto`** (default): does not pass `--engine`; agent-browser defaults to Chrome.
- **`lightpanda`**: forwards `--engine lightpanda` (requires agent-browser v0.25.3+). Lightpanda is 1.3–5.8× faster than Chrome at navigation, but **has no graphics renderer** (cannot take screenshots).
- **`chrome`**: explicitly use Chrome.

`--engine` is injected only for a non-cloud, non-Camofox local session whose engine is not `auto` (`_should_inject_engine`, `tools/browser_tool.py:686`).

#### Lightpanda → Chrome Auto-Fallback

When Lightpanda renders incompletely, Hermes automatically retries with Chrome. `_lightpanda_fallback_reason()` (`tools/browser_tool.py:704`) detects the following for fallback-eligible commands (`open/snapshot/screenshot/eval/click/fill/scroll/back/press/console/errors`):

- the command failed explicitly;
- `snapshot` returned an empty snapshot or one shorter than 20 characters;
- `screenshot` file too small (< 20480 bytes, i.e. Lightpanda's placeholder image).

The fallback opens a temporary Chrome session within the original task (`_run_chrome_fallback_command`, `tools/browser_tool.py:797`); the result is annotated with a `⚠ Lightpanda fallback` warning and carries `browser_engine_fallback` metadata, letting CLI/TUI/gateway users see the engine switch.

### Backend-Resolution Chain

```python
def _get_cloud_provider() -> Optional[CloudBrowserProvider]:
    """Resolution priority (tools/browser_tool.py:489):
    1. config.yaml browser.cloud_provider == "local" → None (cloud disabled)
    2. browser.cloud_provider explicitly specified → looked up via agent.browser_registry
    3. auto-detect: Browser Use → Browserbase (legacy priority order)
    4. None → local mode
    """
```

The resolution result is cached for the process lifetime. The explicit-config branch queries `agent.browser_registry` via `_registry_get_browser_provider()`, so third-party browser plugins (`~/.hermes/plugins/browser/<vendor>/`) can also participate in explicit-config resolution.

**Key design**:
- If `cloud_provider` is set to `local`, cloud fallback is entirely disabled, forcing the local browser.
- **Firecrawl is not in the auto-detect order** (`_LEGACY_PREFERENCE` at `agent/browser_registry.py:107` contains only `browser-use`, `browserbase`). The user must explicitly set `browser.cloud_provider: firecrawl` to use the Firecrawl cloud browser — because Firecrawl shares `FIRECRAWL_API_KEY` with `plugins/web/firecrawl/` (the web-extraction plugin), avoiding silently routing a user who configured the key for web extraction to a paid cloud browser.
- The explicit-config branch deliberately ignores `is_available()`, so the dispatcher raises a precise "X_API_KEY is not set" error rather than silently switching backends (`agent/browser_registry.py:113-145`).

## Core Components

### 1. BrowserProvider ABC (Plugin Interface)

`agent/browser_provider.py` defines the abstract base class `BrowserProvider`, mirroring the shape of `WebSearchProvider`. Subclasses must implement `name`, `is_available`, and three lifecycle methods:

```python
class BrowserProvider(abc.ABC):
    """Abstract base class for cloud browser backends"""

    @property
    @abc.abstractmethod
    def name(self) -> str: ...          # stable short identifier, e.g. browserbase / browser-use / firecrawl

    @property
    def display_name(self) -> str: ...  # name shown in hermes tools, defaults to name

    @abc.abstractmethod
    def is_available(self) -> bool: ... # cheap check (env vars/tokens/optional deps), must not make network requests

    @abc.abstractmethod
    def create_session(self, task_id) -> Dict: ...  # returns session metadata

    @abc.abstractmethod
    def close_session(self, session_id) -> bool: ...

    @abc.abstractmethod
    def emergency_cleanup(self, session_id) -> None: ...  # called on atexit/signal handling, must not raise

    def get_setup_schema(self) -> Dict: ...  # metadata for the hermes tools picker
```

**Session-metadata contract** (preserved verbatim from the legacy `CloudBrowserProvider`): `create_session()` must return a dict containing at least `session_name`, `bb_session_id` (the provider session ID; the old key name is retained for backward compatibility), `cdp_url`, and `features` (`agent/browser_provider.py:90-108`).

**Backward compatibility**: the legacy ABC's `is_configured()` / `provider_name()` are retained as thin delegates (`agent/browser_provider.py:169-175`), so about 6 legacy call sites in `tools.browser_tool` need no changes. The top of `browser_tool.py` also aliases the ABC as `CloudBrowserProvider` and aliases the three plugin classes as `BrowserbaseProvider` etc., as a legacy import surface (`tools/browser_tool.py:91-103`).

### 2. The browser_registry Registry and Dispatch

`agent/browser_registry.py` maintains a central map of registered providers:

```python
_providers: Dict[str, BrowserProvider] = {}   # thread-safe (protected by _lock)

def register_provider(provider: BrowserProvider) -> None: ...   # called when a plugin imports
def get_provider(name: str) -> Optional[BrowserProvider]: ...
def get_active_browser_provider() -> Optional[BrowserProvider]: ...
```

Plugins register an instance at import time via `PluginContext.register_browser_provider()`; `_get_cloud_provider()` routes every cloud-mode `browser_*` call through the registry. The registry is only responsible for **selection** — unlike the web subsystem with its search/extract/crawl "capability" split, each browser provider implements the full `BrowserProvider` lifecycle (`agent/browser_registry.py:30-34`).

### 3. Browser Plugins (`plugins/browser/`)

Three built-in cloud-provider plugins, `kind: backend`, auto-loaded:

| Plugin directory | `provides_browser_providers` | provider class |
|---|---|---|
| `plugins/browser/browser_use/` | `browser-use` | `BrowserUseBrowserProvider` |
| `plugins/browser/browserbase/` | `browserbase` | `BrowserbaseBrowserProvider` |
| `plugins/browser/firecrawl/` | `firecrawl` | `FirecrawlBrowserProvider` |

Each plugin mirrors the `plugins/web/<vendor>/` layout: `provider.py` holds the provider class, `__init__.py::register(ctx)` instantiates it and calls `ctx.register_browser_provider(...)` to register, and `plugin.yaml` declares metadata. Users can also place custom plugins under `~/.hermes/plugins/browser/<name>/` (they must be explicitly enabled in `plugins.enabled`, and take effect only via an explicit `cloud_provider` config).

**Advantage**: adding a new backend only requires implementing the ABC's 5 abstract members and dropping it into `plugins/browser/`; the tool logic stays entirely unchanged.

### 4. Session Management (Thread-Safe)

**Design details**:
- Each task_id has an independent session, supporting parallel browser operations by sub-agents
- Double-checked locking pattern: network calls are made outside the lock, avoiding blocking other threads while holding the lock
- Race protection: re-check the active-session table after the network call completes, preventing duplicate creation

### 5. Command-Execution Architecture

```python
def _run_browser_command(task_id, command, args, timeout):
    # 1. locate the agent-browser CLI
    # 2. get session info (create/reuse)
    # 3. build the command: --cdp <websocket> (cloud) or --session <name> (local)
    # 4. use a temp file (not a pipe) to capture stdout/stderr
    # 5. parse the JSON output
```

**Key decision — temp file instead of pipe**:

`agent-browser` launches a background daemon process, and the daemon inherits the file descriptors. If `capture_output=True` (a pipe) were used, the daemon would keep the pipe fd open, causing `communicate()` to never reach EOF and time out.

Solution: create a temp file with `os.open()` and close the fd immediately after execution, so the daemon no longer blocks reading.

### 6. Concurrency Safety — Independent Socket Directory

```python
task_socket_dir = os.path.join(
    tempfile.gettempdir(),
    f"agent-browser-{session_name}"
)
os.makedirs(task_socket_dir, mode=0o700, exist_ok=True)
browser_env["AGENT_BROWSER_SOCKET_DIR"] = task_socket_dir
```

**Problem**: parallel sub-agents sharing the default socket path cause "Failed to create socket directory: Permission denied".

**Solution**: a separate socket directory per task_id, with permission 0o700 ensuring isolation.

### 7. macOS Unix-Socket Path Fix

```python
def _socket_safe_tmpdir():
    """macOS TMPDIR=/var/folders/xx/.../T/ (~51 chars)
    Appending agent-browser-hermes_... exceeds the 104-byte AF_UNIX limit
    → macOS forces the use of /tmp"""
    if sys.platform == "darwin":
        return "/tmp"
    return tempfile.gettempdir()
```

## Security Design

### Multi-Layer Security Protection

| Layer | Protection | Implementation |
|---|---|---|
| **URL injection protection** | Block API keys embedded in URLs | `agent.redact._PREFIX_RE` detects prefixes like `sk-ant-` (`tools/browser_tool.py:2304`) |
| **SSRF protection** | Block access to private/internal addresses | `is_safe_url()` from `tools.url_safety` (imported as `_is_safe_url`); fail-closed when the security module is unavailable |
| **Website policy** | Blacklisted-domain blocking | `website_policy.check_website_access(url)` |
| **Post-redirect check** | Block redirects to internal addresses | check `final_url` after navigation (`tools/browser_tool.py:2393`) |
| **Secret redaction** | Redact snapshots before sending to the auxiliary LLM | `agent.redact.redact_sensitive_text()` |

**Important**: SSRF protection is enabled only for cloud backends (`_is_local_backend()`, `tools/browser_tool.py:621`). Local backends (Camofox, or local Chromium/Lightpanda without a cloud provider) skip this check, because the Agent already has full local network access via the terminal tool, remote internal resources are unreachable, and the check has no security value.

### Bot-Detection Pre-Warning

```python
# tools/browser_tool.py:2435-2441
blocked_patterns = [
    "access denied", "access to this page has been denied",
    "blocked", "bot detected", "verification required",
    "please verify", "are you a robot", "captcha",
    "cloudflare", "ddos protection", "checking your browser",
    "just a moment", "attention required"
]
if any(pattern in title_lower for pattern in blocked_patterns):
    response["bot_detection_warning"] = "..."
```

When a navigated page's title contains bot-detection keywords, it proactively warns and provides solutions (delay the operation / enable stealth mode / switch sites).

## Toolset (10 Tools)

| Tool | Function |
|---|---|
| `browser_navigate` | Navigate to a URL, automatically returning a compact snapshot |
| `browser_snapshot` | Get the page's accessibility-tree snapshot |
| `browser_click` | Click the element identified by a ref (@e1, @e5) |
| `browser_type` | Type text into an input field |
| `browser_scroll` | Scroll up/down (repeated 5 times to ensure effective movement) |
| `browser_back` | Browser back |
| `browser_press` | Key press (Enter/Tab/Escape, etc.) |
| `browser_console` | Get console output and JS errors |
| `browser_get_images` | Extract page image URLs and alt text |
| `browser_vision` | Screenshot + vision-AI analysis |

### Auto-Snapshot Optimization

After `browser_navigate` succeeds, it **automatically gets a compact snapshot**, so the model need not make an extra `browser_snapshot` call. This saves one API round-trip.

### Vision Tool

```python
def browser_vision(question, annotate=False):
    # 1. screenshot (supports --annotate to overlay element labels)
    # 2. Base64-encode
    # 3. call the vision model via call_llm(task="vision")
    # 4. return the analysis result + screenshot path
    # 5. on failure, keep the screenshot file for the user to view
```

**Graceful degradation**: if the screenshot succeeds but vision analysis fails, keep the screenshot file and tell the user they can view it via `MEDIA:<path>`.

### JavaScript Evaluation

`browser_console(expression="...")` executes JavaScript in the page context, equivalent to the DevTools Console:

```javascript
// example: get the page title
document.title

// example: count the number of links
document.querySelectorAll("a").length
```

## Lifecycle Management

### Background Cleanup Thread

```python
# tools/browser_tool.py:1183 — overridable via the BROWSER_INACTIVITY_TIMEOUT environment variable
BROWSER_SESSION_INACTIVITY_TIMEOUT = int(os.environ.get("BROWSER_INACTIVITY_TIMEOUT", "300"))

def _browser_cleanup_thread_worker():
    """First reaps orphaned sessions left by the previous process at startup,
    then checks every 30 seconds, cleaning up sessions that have timed out with no activity.
    Sleep is sliced into 1-second chunks to respond quickly to stop signals."""
```

**Design consideration**: the timeout is set to 5 minutes, leaving ample time for LLM reasoning (especially when a sub-agent executes a multi-step browser task).

### Emergency Cleanup

```python
atexit.register(_emergency_cleanup_all_sessions)  # on process exit
```

**Use only atexit, do not hijack SIGINT/SIGTERM**: earlier versions installed signal handlers that called `sys.exit()`, but this conflicted with prompt_toolkit's async event loop, making the process unkillable.

### Auto-Recording

```yaml
# config.yaml
browser:
  record_sessions: true
```

Recording starts automatically on first navigation, and a `.webm` file is saved when the session closes. Recordings older than 72 hours are cleaned up automatically.

## Design Advantages

### Compared with Traditional Selenium/Playwright Approaches

| Dimension | Traditional approach | Hermes Browser Tool |
|---|---|---|
| Page representation | HTML/DOM (hard for the LLM to understand) | accessibility tree (structured text) |
| Element location | XPath/CSS selectors | ref IDs (@e1, @e5) |
| Multi-backend | Requires rewriting code | Pluggable ABC + registry, automatic backend selection |
| Security | No built-in protection | SSRF + injection + policy, three-layer protection |
| Concurrency | Requires manual management | task_id automatic isolation |
| Cleanup | Prone to leaks | Background thread + atexit dual safeguard |
| Vision | Requires extra integration | Built-in vision tool |

### Advantages of the Accessibility Tree

A traditional HTML snapshot contains a lot of styling and structural noise. The accessibility tree retains only:
- Interactive elements (buttons, links, input fields)
- Semantic roles (heading, button, link, textbox)
- Visible text content
- Element relationships

This lets the LLM understand the page structure and make operational decisions with fewer tokens.

## Configuration and Operation

### Local Mode (Zero Cost)

```bash
# install agent-browser
npm install -g agent-browser
agent-browser install --with-deps  # download Chromium + system libraries
```

### Cloud Mode

```yaml
# config.yaml
browser:
  cloud_provider: browser-use  # or browserbase, firecrawl, local
  engine: auto                 # local engine: auto / lightpanda / chrome
  allow_private_urls: false    # SSRF protection (enabled by default)
  command_timeout: 30          # command timeout (seconds)
  record_sessions: false       # auto-recording
  camofox:
    managed_persistence: false # Hermes-managed Camofox profile persistence
```

### CDP Direct-Connect Mode

```bash
export BROWSER_CDP_URL="ws://localhost:9222/devtools/browser/xxx"
# or an HTTP discovery endpoint
export BROWSER_CDP_URL="http://localhost:9222"
```

### Camofox Anti-Detection Mode

```bash
export CAMOFOX_URL="http://localhost:9377"
```

Once `CAMOFOX_URL` is set, all browser operations are routed through the Camofox REST API (instead of the agent-browser CLI); Camofox is a local backend and skips the SSRF check. The implementation is in `tools/browser_camofox.py`, and `is_camofox_mode()` returns `bool(get_camofox_url())`.

**Hermes-managed persistence**: controlled by `browser.camofox.managed_persistence` in `config.yaml` (`tools/browser_camofox.py:111`). When enabled, Hermes sends a deterministic `userId` derived from the current profile (see `get_camofox_identity()` in `tools/browser_camofox_state.py`, based on `uuid5`), making Camofox map to the same persistent browser-profile directory across restarts.

**Externally-managed sessions**: when an integration owns its own visible Camofox browser, a shared identity can be set via the `CAMOFOX_USER_ID` / `CAMOFOX_SESSION_KEY` environment variables (or `user_id` / `session_key` under the `browser.camofox` config), so Hermes operates within the same browser profile rather than creating a new private session (`_camofox_identity_override()`, `tools/browser_camofox.py:123`). When combined with `CAMOFOX_ADOPT_EXISTING_TAB` (or the `adopt_existing_tab` config), after a gateway restart Hermes re-adopts the tab already open in Camofox rather than creating a new one (`_adopt_existing_tab()`, `tools/browser_camofox.py:170`).

## Lightpanda Engine (v0.13.0+, PR #20451)

`tools/browser_tool.py:407+` introduces `_get_browser_engine()`, supporting selection of the local browser engine:

```yaml
# config.yaml
browser:
  engine: "auto"        # auto | lightpanda | chrome
```

**Validation set** (`browser_tool.py:559`): `{"auto", "lightpanda", "chrome"}`; other values are rejected.

| Engine | Strengths | Limitations |
|------|------|------|
| `chrome` | Full features, video recording, extensions, complex-JS compatibility | Slow |
| `lightpanda` | Navigation **1.3-5.8x faster than Chrome**, extremely low resource usage | No GUI, no video recording, complex JS may be incompatible |
| `auto` (default) | Let agent-browser decide for itself | Depends on the environment |

### Automatic Chrome Fallback

`_lightpanda_fallback_reason(engine, command, result)` (`browser_tool.py:588`) — when a Lightpanda command fails, automatically retry with Chrome:

```
Lightpanda 'click' failed (timeout); retried with Chrome.
```

The reason field is written into a user-visible reason exposed to the agent, making it easy for the LLM to understand why a "switched" notice appears in the response.

### Error-Handling Robustification (v0.13.0 post-release)

- `48bf0ea24` — on config read failure, fall through to autodetect (no longer a hard error)
- `3170c8d44` — when cloud-provider resolution is None, **do not cache this transient state** (avoiding a wrong None being permanently cached)

## Persistent CDP Connection — 180x Speedup for `browser_console` (v0.14.0+)

`tools/browser_cdp_tool.py:301` `browser_cdp`: all `browser_console` calls now **share a single WebSocket connection to Chrome**, instead of starting a new DevTools session each time.

| Mode | Before | Now |
|------|------|------|
| A single `browser_console` | ~2 seconds (establishing a DevTools session) | ~10 ms |
| Speedup factor | — | **~180×** |

Actual page interaction goes from "laggy" to "buttery smooth."

## Cloud-Metadata SSRF Floor (v0.13.0+)

`tools/url_safety.py:37-45`, `tools/browser_tool.py:2325,2334,2399-2411`: the browser tool **hard-denies** access to cloud-metadata endpoints (`169.254.169.254`, `metadata.google.internal`, etc.), and even setting `allow_private_urls=true` cannot bypass it. Returns: "Blocked: URL targets a cloud metadata endpoint".

Closes one of the v0.13.0 P0s.

## 2026-05-31 Increment — CDP DOM-Node Serialization Downgrade + Vision Early 4 MB Cap

### 1. Auto-Downgrade on CDP DOM-Node Serialization Crash (#35385, `92ad7cc62`)

**Problem**: `browser_console(expression="document.body")` returns the CDP protocol error `"Object reference chain is too long"` instead of a useful result.

Root cause:

- `Runtime.evaluate`'s `returnByValue=true` makes Chrome **deep-serialize** the result.
- A live DOM Node / NodeList / Window internally references itself recursively, and deep serialization exceeds CDP's recursion guard → **the entire call fails** (a protocol-level error, not a JS exception).
- `_browser_eval` surfaces this error verbatim, and the model cannot understand it.

Fix (two paths):

| Path | Fix |
|---|---|
| `browser_supervisor.evaluate_runtime` | On seeing the ref-chain error, **auto-retry once** with `returnByValue=false` → Chrome returns the node's description string (consistent with the existing downgrade path for `document.querySelector()`) |
| `browser_tool._browser_eval` (CLI subprocess fallback) | The subprocess cannot retry → turn the ref-chain error into an **actionable hint**: "extract a primitive value (e.g. `document.body.tagName`) or use `JSON.stringify(...)` to serialize what you need" |

**Does not rewrite expressions**: normal eval (`1+41 → 42`) is unaffected — `returnByValue=true` is still the cheaper path for primitives.

The test `tests/tools/test_browser_eval_supervisor_path.py:+32 lines` asserts both paths are covered.

### 2. Vision 4 MB Embed Cap Moved Earlier to Load Time (#35732, `0ffbcbbe7`)

**Problem**:

- Old logic: an image tool-result was resized only at the 20 MB hard ceiling.
- 5–20 MB images passed through the native fast path into the conversation history.
- Anthropic's single-image base64 5 MB limit → every subsequent API call is then rejected (the image is resent repeatedly within the history), wedging the session.

Fix: resize at load time per a **4 MB embed cap** (4 MB base64 ≈ 5.5 MB binary, which exceeds Anthropic's 5 MB limit and would be rejected, so 4 MB is a safe boundary).

### 3. Vision Fail Immediately on Non-Retryable (`b4cf114f6`, #35221)

`fail fast on non-retryable image download errors` — 4xx (auth failure, not found) no longer go through 3 retries.

---

## Relationship to Other Systems

- [[auxiliary-client-architecture]] — browser_vision calls via call_llm(task="vision")
- [[tool-registry-architecture]] — the 10 browser tools are registered via registry.register()
- [[web-tools-architecture]] — the docs recommend preferring web_search/web_extract for simple information retrieval
- [[security-defense-system]] — the browser tool's SSRF and injection protections are part of the overall security
- [[mcp-and-plugins]] — cloud browser backends are now loaded as `plugins/browser/<vendor>/` plugins
