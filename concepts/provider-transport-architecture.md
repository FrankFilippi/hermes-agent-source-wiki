---
title: Provider Transport Architecture
created: 2026-04-18
updated: 2026-05-20
type: concept
tags: [architecture, module, provider, transport, api-dispatch, provider-profile]
sources: [agent/transports/base.py, agent/transports/, providers/base.py, providers/__init__.py, plugins/model-providers/]
---

# Provider Transport — Unified Abstraction of the API Path

## Overview

Provider Transport is an architecture-level refactor introduced in **v2026.4.17+**, abstracting the API data path of all providers (Anthropic Messages, OpenAI Chat Completions, OpenAI Responses API, AWS Bedrock) behind a unified ABC. It lives in `agent/transports/` and replaces the `if api_mode == "anthropic_messages": ... elif ...` branch checks that were previously scattered throughout `run_agent.py`.

By v0.14.0 (HEAD 2026-05-19), this architecture works in tandem with a **second-layer abstraction `ProviderProfile`**: a transport handles the *protocol path* (four categories by `api_mode`), while `ProviderProfile` handles a *single provider's declarative config and quirks*. All ~33 providers have been pushed down into pluggable plugins under `plugins/model-providers/<name>/`.

**Core philosophy**:
- **Transport**: a provider's message conversion, tool conversion, kwargs building, and response normalization should be aggregated in a single class, rather than scattered across call sites.
- **ProviderProfile**: a provider's auth, endpoints, client quirks, and request quirks should be declared in a single data class, rather than passing 20+ boolean flags into the transport.

> **2026-05 second-phase refactor**: the `providers/` module (the `ProviderProfile` ABC) fills in the "which provider" half. Transport owns `api_mode` (the data path), and Provider Profile owns provider identity / auth / endpoint / quirks / aux defaults — **the two are orthogonal**. All 33 provider profiles ship as `plugins/model-providers/<name>/`. See "Provider Profile Plugin System" below for details.

> **New companion component since v0.13.0**: [[provider-plugin-system]] — the `providers/base.py:39 ProviderProfile` ABC + the 29 built-in plugins in `plugins/model-providers/`. **Transport takes the data path, Profile takes provider metadata**: transports are few and stable (4), profiles are many and frequently new.

## HEAD-era transport registry

`agent/transports/__init__.py:51-68` `_discover_transports()`:

```python
def _discover_transports() -> None:
    try: import agent.transports.anthropic       # api_mode == anthropic_messages
    except ImportError: pass
    try: import agent.transports.codex            # api_mode == codex_responses
    except ImportError: pass
    try: import agent.transports.chat_completions # api_mode == chat_completions (default)
    except ImportError: pass
    try: import agent.transports.bedrock          # api_mode == bedrock_converse (added in v0.11.0)
    except ImportError: pass
```

File listing (HEAD, line counts):

```
anthropic.py            179   Anthropic Messages
chat_completions.py     629   OpenAI-style (covers most providers)
bedrock.py              154   AWS Bedrock Converse (v0.11.0 #13814)
codex.py                283   OpenAI Responses + Codex
codex_app_server.py     399   Codex app-server (@kshitijk4poor)
codex_app_server_session.py 810
codex_event_projector.py 312
hermes_tools_mcp_server.py 233 MCP outbound
base.py                  89   ABC
types.py                162   NormalizedResponse / ToolCall / Usage
__init__.py              68   registry + lazy discovery
```

The `api_mode` string is the coupling point with [[provider-plugin-system]]:

```python
profile = get_provider_profile("nvidia")         # ProviderProfile(api_mode="chat_completions", ...)
transport = get_transport(profile.api_mode)      # ChatCompletionsTransport()
```

## Architecture Principles

### Four abstract methods + three optional hooks

```python
# agent/transports/base.py
class ProviderTransport(ABC):
    @property
    @abstractmethod
    def api_mode(self) -> str:
        """The api_mode string this transport handles (e.g. 'anthropic_messages')"""

    @abstractmethod
    def convert_messages(self, messages, **kwargs) -> Any:
        """OpenAI-format messages → provider-native format"""

    @abstractmethod
    def convert_tools(self, tools) -> Any:
        """OpenAI tool definitions → provider-native format"""

    @abstractmethod
    def build_kwargs(self, model, messages, tools=None, **params) -> Dict:
        """Assemble the full API-call kwargs (usually calls the first two methods internally)"""

    @abstractmethod
    def normalize_response(self, response, **kwargs) -> NormalizedResponse:
        """Raw response → the shared NormalizedResponse type (the only method that returns a transport-layer type)"""

    # ── Optional hooks ────────────────────────────────────
    def validate_response(self, response) -> bool: ...       # structural validation
    def extract_cache_stats(self, response) -> Optional[Dict]: ...  # cache hit/create extraction
    def map_finish_reason(self, raw_reason) -> str: ...      # stop reason mapping
```

**Design points**:
- A transport is **responsible only for the data path** — it does not manage client lifecycle, streaming, auth, credential refresh, retry, or interrupt handling — all of those live on `AIAgent`.
- `normalize_response` is the only method that returns a transport-layer type (`NormalizedResponse`); the other methods return provider-native structures.

### Implemented Transports

| Transport | File | Lines (v0.12.0) | api_mode | Coverage |
|-----------|------|------|----------|------|
| `AnthropicTransport` | `transports/anthropic.py` | 179 | `anthropic_messages` | Claude (direct, OAuth, Nous Portal) |
| `ChatCompletionsTransport` | `transports/chat_completions.py` | 614 | `chat_completions` | ~16 OpenAI-compatible providers (OpenRouter, Nous, Gemini, DeepSeek, NVIDIA, Qwen, Ollama, Kimi, Novita, Azure Foundry, etc.) |
| `ResponsesApiTransport` | `transports/codex.py` | 283 | `codex_responses` | OpenAI Codex, xAI Grok (Responses API) |
| `BedrockTransport` | `transports/bedrock.py` | 154 | `bedrock_converse` | AWS Bedrock (Converse API) |
| `NormalizedResponse` etc. | `transports/types.py` | 162 | — | Shared response types (`NormalizedResponse`, `ToolCall`, `Usage`) |
| Base class + registry | `transports/base.py` + `__init__.py` | 89 + 68 | — | ABC + `get_transport()` lazy discovery |

> Note: the actual `api_mode` strings are `anthropic_messages`, `chat_completions`, `codex_responses`, `bedrock_converse` (see the `register_transport(...)` call at the end of each transport file).

### Codex App Server Runtime (optional)

Beyond the four data-path transports above, `agent/transports/` also has a set of **Codex App Server** files — a *runtime* (not a transport ABC subclass) that is enabled when the user's active provider is a local `codex` CLI installation:

| File | Lines | Responsibility |
|------|------|------|
| `transports/codex_app_server.py` | 399 | `CodexAppServerClient` — drives the `codex app-server` subprocess |
| `transports/codex_app_server_session.py` | 810 | `CodexAppServerSession` — one session per `AIAgent`, reused across turns |
| `transports/codex_event_projector.py` | 312 | Projects codex events back into Hermes's messages list |
| `transports/hermes_tools_mcp_server.py` | 233 | MCP server that exposes Hermes tools to the codex subprocess |
| `agent/codex_runtime.py` | 448 | `run_codex_app_server_turn` / `run_codex_stream` / `run_codex_create_stream_fallback` — Codex runtime functions extracted from `AIAgent` |

Each function in `codex_runtime.py` takes `agent` (the parent `AIAgent`) as its first argument; `AIAgent` keeps thin forwarding methods for backward compatibility. `run_codex_app_server_turn` is called by `run_conversation()` when `agent.api_mode == "codex_app_server"`, returning a dict of the same shape as the chat_completions path.

### Registry: lazy discovery

```python
# agent/transports/__init__.py
def get_transport(api_mode: str):
    """Imports the corresponding transport module on demand, triggering its
    module-level register_transport() call. Returns None when not registered —
    the call site can check for None and fall back to the legacy path."""
    ...

def register_transport(api_mode: str, transport_cls: type) -> None:
    """Called by a transport module at import time to register itself with the registry"""
    ...
```

`transports/anthropic.py` is imported only on the first `get_transport("anthropic_messages")` call — **deferred until actual use**, so startup does not slow down from importing a pile of SDKs. On a miss, `get_transport()` re-runs `_discover_transports()` to avoid the registry being only partially filled due to tests or out-of-order imports. `_discover_transports()` wraps each transport module's import in `try/except ImportError` — if some provider SDK is not installed, it does not affect the other transports.

## ProviderProfile — the Second-Layer Abstraction (pluggable providers)

Transports are split into four categories by `api_mode`, but different providers under the same `api_mode` still have many differences (max_tokens defaults, reasoning config placement, temperature handling, extra_body fields, model-catalog endpoints, etc.). v0.14.0 converges these differences into the **`ProviderProfile`** data class and pushes all ~33 providers down into plugins.

### ProviderProfile ABC

```python
# providers/base.py
@dataclass
class ProviderProfile:
    # Identity
    name: str
    api_mode: str = "chat_completions"
    aliases: tuple = ()
    # Human-readable metadata
    display_name: str = ""
    description: str = ""
    signup_url: str = ""
    # Auth and endpoints
    env_vars: tuple = ()
    base_url: str = ""
    models_url: str = ""        # explicit models endpoint; if absent, falls back to {base_url}/models
    auth_type: str = "api_key"  # api_key|oauth_device_code|oauth_external|copilot|aws_sdk
    supports_health_check: bool = True
    # Model catalog
    fallback_models: tuple = ()
    hostname: str = ""
    # Client / request quirks
    default_headers: dict = field(default_factory=dict)
    fixed_temperature: Any = None        # OMIT_TEMPERATURE sentinel = do not send
    default_max_tokens: int | None = None
    default_aux_model: str = ""          # cheap model for auxiliary tasks

    # ── Overridable hooks (complex providers override in subclasses) ──
    def get_hostname(self) -> str: ...
    def prepare_messages(self, messages) -> list: ...
    def build_extra_body(self, *, session_id=None, **ctx) -> dict: ...
    def build_api_kwargs_extras(self, *, reasoning_config=None, **ctx) -> tuple[dict, dict]: ...
    def fetch_models(self, *, api_key=None, timeout=8.0) -> list[str] | None: ...
```

`ProviderProfile` is **declarative** — it describes provider behavior and does not own client construction, credential rotation, or streaming (those still live in `AIAgent`). The default `fetch_models` implementation hits `{models_url or base_url}/models` with Bearer auth, carrying a `hermes-cli/<ver>` UA (to get past some providers' WAFs); complex providers override it in subclasses:

- **`AnthropicProfile`** — uses `x-api-key` + `anthropic-version` headers instead of Bearer
- **`OpenRouterProfile`** — public catalog (no auth needed) + `_CACHE`; `build_extra_body` injects provider preferences and the Pareto Code router; `build_api_kwargs_extras` stuffs the whole `reasoning_config` into `extra_body.reasoning` and attaches an `x-grok-conv-id` header for Grok models routed via OpenRouter
- **Gemini** — `thinking_config` translation

### Plugin Layout and Registry

```
plugins/model-providers/
├── README.md
├── openrouter/
│   ├── __init__.py      # calls register_provider(profile) at import time
│   └── plugin.yaml      # manifest: name, kind: model-provider, version, description
├── anthropic/ ...
└── ...                  # 29 bundled plugin directories in total
```

`providers/__init__.py` is the registry, providing `register_provider()`, `get_provider_profile()`, and `list_providers()`. Discovery is **lazy** — `_discover_providers()` runs on the first call to `get_provider_profile()` / `list_providers()`, in a three-step order:

1. **Bundled plugins** — `<repo>/plugins/model-providers/<name>/` (shipped with the repo, 29 directories)
2. **User plugins** — `$HERMES_HOME/plugins/model-providers/<name>/` (last-writer-wins per `register_provider()`; can override any bundled profile)
3. **Legacy single-file** — `providers/<name>.py` (backward compatible, via `pkgutil.iter_modules`)

Each plugin directory's `__init__.py` self-registers by calling `register_provider(profile)` at import time. Each `_import_plugin_dir()` is wrapped in `try/except` — a single plugin failing to load only warns, and does not affect the others.

### Each Layer Auto-Wires from the Registry

Adding a new provider only requires dropping a directory under `plugins/model-providers/`, with no changes elsewhere — all the following layers read from the registry:

| Layer | Purpose |
|----|------|
| `hermes_cli/auth.py` | Extends `PROVIDER_REGISTRY` with each api-key profile |
| `hermes_cli/models.py` | Extends `CANONICAL_PROVIDERS`, calls `profile.fetch_models()` in `provider_model_ids()` |
| `hermes_cli/doctor.py` | Adds a `/models` health check for each `auth_type="api_key"` profile |
| `hermes_cli/config.py` | Injects each `env_var` into `OPTIONAL_ENV_VARS` |
| `hermes_cli/runtime_provider.py` | Falls back to reading `profile.api_mode` when URL detection fails |
| `agent/model_metadata.py` | Uses `profile.get_hostname()` for hostname→provider reverse lookup |
| `agent/auxiliary_client.py` | Prefers `profile.default_aux_model` |
| `transports/chat_completions.py::_build_kwargs_from_profile()` | Runs `prepare_messages` / `build_extra_body` / `build_api_kwargs_extras` on every call |
| `run_agent.py` | Passes `provider_profile=<ProviderProfile>`, so the transport takes the profile path instead of the legacy flag path |

### Providers added after 2026-04-29

| Provider | Plugin directory | Key points |
|----------|---------|------|
| xAI Grok | `xai/` (`api_mode=codex_responses`) | Grok goes through the xAI Responses API; the OAuth for SuperGrok subscriptions is handled at the credential layer (`providers.xai-oauth` in `auth.json`, loopback PKCE in `agent/credential_sources.py`), not in the profile |
| NovitaAI | `novita/` | OpenAI-compatible, `base_url=https://api.novita.ai/openai/v1` |
| Azure Foundry | `azure-foundry/` | OpenAI-compatible endpoint (per-resource base_url supplied by the user); optional Microsoft Entra ID keyless auth — see `agent/azure_identity_adapter.py`, which uses `azure-identity`'s `DefaultAzureCredential` chain when `auth_mode=entra_id` (lazily imported) |
| NVIDIA NIM | `nvidia/` | `base_url=https://integrate.api.nvidia.com/v1`, `default_max_tokens=16384`; when the NVIDIA Cloud base_url is hit, `_apply_client_headers_for_base_url()` appends a billing origin header |

In addition, `hermes_cli/proxy/` (`__init__.py` / `cli.py` / `server.py` / `adapters/`) is a **local OpenAI-compatible proxy**: it listens on `127.0.0.1:<port>`, discards the client's `Authorization` header, and attaches the user's already-logged-in OAuth provider credentials to the forwarded request (automatically refreshing when credentials are near expiry), letting external apps borrow the user's subscription. The first first-class adapter is `nous` (Nous Portal).

## Codex App-Server Runtime (optional opt-in, #24182)

Beyond the four standard transports above, Hermes also offers an **optional alternative runtime**: it hands each turn of OpenAI/Codex models to a `codex app-server` subprocess, instead of going through Hermes's own tool-dispatch loop. **The default behavior is unchanged.**

| Module | File | Lines | Responsibility |
|------|------|------|------|
| App-Server client | `transports/codex_app_server.py` | 368 | A newline-delimited JSON-RPC 2.0 speaker over stdio: spawns `codex app-server`, init handshake, request/response, notification queue, server-initiated request queue (approval round-trips), interruptible blocking reads |
| Session adapter | `transports/codex_app_server_session.py` | 810 | `CodexAppServerSession` — one lazy session per `AIAgent` instance |
| Event projector | `transports/codex_event_projector.py` | 312 | Translates codex's `item/*` notifications back into Hermes's standard `{role, content, tool_calls, tool_call_id}` message shape, so that memory/skills review still works |

How to enable:
- `_VALID_API_MODES` gains `codex_app_server` (`hermes_cli/runtime_provider.py`)
- `_maybe_apply_codex_app_server_runtime()` is called at the end of `_resolve_runtime_from_pool_entry()` — it rewrites api_mode to `codex_app_server` **only when** `model.openai_runtime: codex_app_server` is set in config.yaml **and** the provider belongs to `{openai, openai-codex}`. Other providers (anthropic, openrouter, etc.) are not re-routed
- `AIAgent.run_conversation()` calls `_run_codex_app_server_turn()` when `self.api_mode == "codex_app_server"`, delegating to `CodexAppServerSession`

Note that `codex_app_server` is not a transport registered via the standard `register_transport()` — it is a separate runtime path that `AIAgent` branches to directly, on par with the four standard transports but going through a subprocess protocol.

## Integration Points in run_agent.py

`AnthropicTransport`, `ChatCompletionsTransport`, `BedrockTransport`, and `ResponsesApiTransport` replace the **20+ places in `run_agent.py` that directly called provider adapter functions**:

| Scenario | New method |
|------|--------|
| Main kwargs build (dispatch by api_mode) | `transport.build_kwargs(...)` |
| Memory flush (build_kwargs + normalize) | `_tflush.build_kwargs` / `_tfn.normalize_response` |
| Iteration-cap summary + retry | `_tsum.build_kwargs` / `_tsum.normalize_response` |
| Response structure validation | `transport.validate_response` |
| Finish reason mapping (Anthropic stop_reason → OpenAI) | `transport.map_finish_reason` |
| Normalization of truncated responses | `transport.normalize_response` |
| Cache hit/create stats extraction | `transport.extract_cache_stats` |
| Main normalize loop | `transport.normalize_response` |

All adapter imports under the transport-method call paths are fully converged inside the transport classes; `run_agent.py` itself no longer directly imports functions like `anthropic_adapter`.

**Zero direct adapter imports remaining** (referring to the transport-method call paths).

### codex app-server runtime path

Beyond the transport-based synchronous data path, a separate runtime path was also added: when `agent.api_mode == "codex_app_server"`, `run_conversation()` no longer goes through the transport's `build_kwargs` / `normalize_response`, but instead calls `run_codex_app_server_turn()` at `agent/codex_runtime.py:28`, which drives a `codex app-server` subprocess to complete the entire turn of conversation. This path manages the session via `CodexAppServerSession` (`transports/codex_app_server_session.py`) and uses `codex_event_projector.py` to project app-server events back into Hermes's internal event stream.

The auxiliary client (`agent/auxiliary_client.py`) has also migrated to transports (the compression, memory flush, and session summarization paths).

## Design Advantages

### Comparison with the Old Architecture

| Dimension | Old approach | Transport ABC |
|------|--------|---------------|
| Branch code | `if api_mode == ...` checks scattered through `run_agent.py` | Single point `get_transport(api_mode)` |
| Adding a new provider | Change multiple places (conversion, normalize, cache stats...) | Add one transport subclass |
| Testing | Hard to test message/tool conversion in isolation | Each method can be unit-tested independently |
| Circular dependencies | Easy to hit | Zero — a transport only imports `base` / `types` |
| Startup overhead | May eager-import all SDKs | Lazy import, loaded on demand |

### Single Responsibility

- **Transport**: message/tool format conversion + response normalization
- **AIAgent**: client lifecycle, streaming, auth, retry, interrupt
- **Adapter** (old code): retained, the transport delegates to it internally, deprecated gradually

### Migration Status

| api_mode | Transport / Runtime | Status |
|----------|---------------------|------|
| `anthropic_messages` | AnthropicTransport (delegates to `anthropic_adapter.py`) | All paths complete |
| `chat_completions` | ChatCompletionsTransport (profile path + legacy flag path) | All paths complete |
| `codex_responses` | ResponsesApiTransport (delegates to `codex_responses_adapter.py`) | All paths complete |
| `bedrock_converse` | BedrockTransport | All paths complete |
| `codex_app_server` | `codex_runtime.py` + `CodexAppServerSession` (optional subprocess runtime) | Complete |
| Provider declarations | `ProviderProfile` plugins (29 bundled, ~33 providers) | Complete |
| Auxiliary Client (compression/memory) | Migrated to Transport | Complete |

## ProviderProfile ABC — Full Provider Pluginization (v0.13.0+)

ProviderTransport abstracted out the **data path**; v0.13.0 further abstracts out **provider metadata + the integration lifecycle**, letting anyone plug in a third-party provider as a **plugin**, without touching core.

`providers/base.py:39` defines the `ProviderProfile` ABC; `plugins/model-providers/` houses **20+ provider subdirectories** as pluggable plugins (each containing `plugin.yaml` + a registration function).

```
providers/
├── base.py          # ProviderProfile ABC (line 39)
└── __init__.py      # registration entry point

plugins/
└── model-providers/
    ├── arcee/
    ├── azure-foundry/
    ├── gmi-cloud/
    ├── lm-studio/
    ├── minimax-oauth/
    ├── novita-ai/        # v0.14.0
    ├── tencent-tokenhub/
    └── ...
```

Provider metadata (auth method, `hermes doctor` checks, model-discovery endpoint, pricing manifest, etc.) has been moved out of core code; the model catalog is now **pure-data + plugin** driven.

## Relationship to Other Systems

- [[auxiliary-client-architecture]] — auxiliary_client has migrated to Transport
- [[smart-model-routing]] — the transport dispatches based on api_mode and works together with model routing; ProviderProfile provides model metadata
- [[interrupt-and-fault-tolerance]] — interrupt and retry still live in the AIAgent layer, not in the transport's responsibility
- [[prompt-caching-optimization]] — cache stats are exposed via the `extract_cache_stats` hook

## Related Files

- `providers/base.py` (184 lines) — `ProviderProfile` data class + `OMIT_TEMPERATURE` sentinel
- `providers/__init__.py` (191 lines) — provider registry + lazy plugin discovery
- `plugins/model-providers/<name>/` — 29 bundled provider plugins (`__init__.py` + `plugin.yaml`)
- `agent/transports/base.py` (89 lines) — `ProviderTransport` ABC
- `agent/transports/types.py` (162 lines) — `NormalizedResponse` shared types
- `agent/transports/__init__.py` (68 lines) — transport registry + lazy discovery
- `agent/transports/anthropic.py` (179 lines) — Anthropic Messages
- `agent/transports/chat_completions.py` (614 lines) — Chat Completions
- `agent/transports/codex.py` (283 lines) — OpenAI Responses API
- `agent/transports/bedrock.py` (154 lines) — AWS Bedrock Converse
- `agent/transports/codex_app_server*.py` — Codex App Server subprocess runtime
- `agent/codex_runtime.py` (448 lines) — Codex runtime functions (app-server / Responses streaming)
- `agent/azure_identity_adapter.py` — Microsoft Entra ID adapter for Azure Foundry
- `hermes_cli/proxy/` — local OpenAI-compatible proxy (OAuth providers)
- `run_agent.py` — 10+ integration points
