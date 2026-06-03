---
title: Smart Model Routing
created: 2026-04-08
updated: 2026-05-31
type: concept
tags: [architecture, module, model-routing, performance, caching, anthropic, provider-plugin, model-picker, catalog-ttl]
sources: [agent/model_metadata.py, agent/models_dev.py, hermes_cli/model_switch.py, hermes_cli/model_normalize.py, hermes_cli/model_catalog.py, providers/, plugins/model-providers/]
---

> Since v0.13.0, all 30 providers go through the `providers/base.py:ProviderProfile` ABC + the `plugins/model-providers/<name>/` plugin directories. Provider behavior is *declarative*, read by the transport layer, and is no longer hardcoded into `model_metadata.py`. See [[provider-profile-plugins]].
>
> **2026-05-29 model catalog increment (hermes-agent `689ef5e2`)**:
>
> - **`claude-opus-4-8` + `claude-opus-4-8-fast`** added (`feat: add claude-opus-4.8 and claude-opus-4.8-fast (#34003)`, commit `1a7479573`) — verified: `agent/anthropic_adapter.py:98` (`"claude-opus-4-8": 128_000`), `agent/model_metadata.py:144-145` (lists both `claude-opus-4-8` and the dotted form `claude-opus-4.8`, both with 1,000,000 ctx), `agent/usage_pricing.py:89-111`, `hermes_cli/models.py:35-36,144`, `website/static/api/model-catalog.json`
> - **`gemini-3.5-flash`** added to the OpenRouter + Nous lists (`5e7c2ffa9`, #34581) — verified: `hermes_cli/models.py:52,159`. **Note**: `gemini-3-flash-preview` is still the default aux model at `agent/auxiliary_client.py:262,274,417,418` and elsewhere; this replacement is limited to the two lists and is not a global replacement.
> - **`step-3.7-flash` replaces `step-3.5-flash`** (OpenRouter + Nous, `f2d88c820`); on Vercel 403, falls back to raw.github (`bc736ff54`)
> - **OpenCode-Go `mimo-v2.5-pro`** max_tokens cap raised to 131072 (`8cf6b3da9`)
> - **`/model` and `hermes model` lists unified** + disk cache (`3a9bc9d88`, #33867)
>
> See [[2026-05-29-update#2-模型目录更新]].

# Smart Model Routing

> **v0.13.0+ important changes**: The provider dimension of model routing is now provided by the [[provider-plugin-system]] —
> `providers/base.py:39 ProviderProfile` ABC + the `plugins/model-providers/` 29 built-in provider plugins, where each profile exposes hooks such as `get_hostname()` / `fetch_models()` / `default_aux_model`, serving as the **first stop** of this page's resolution chain.
> See [[provider-plugin-system]].
>
> **v0.12.0+ Remote model catalog manifest**: The model catalog for OpenRouter + Nous Portal is no longer hardcoded in the repo, and is instead pulled from a remote manifest (PR #16033). New models become visible **without requiring a release**.

## Providers / Inference Paths Added in v0.11.0 - v0.14.0

| Path | Description | api_mode |
|------|------|---------|
| **xAI Grok via SuperGrok OAuth (1M ctx)** | grok-4.3 upgraded to 1M token; `hermes auth add xai-oauth` | xAI Responses |
| **GPT-5.5 via Codex OAuth** | ChatGPT Pro subscription; live model discovery | Codex Responses |
| **AWS Bedrock native** (Converse API) | `agent/transports/bedrock.py` | bedrock_converse |
| **NVIDIA NIM** | native | chat_completions |
| **Arcee AI** | — | chat_completions |
| **Step Plan** (StepFun) | — | chat_completions |
| **Google Gemini CLI OAuth** | `agent/google_code_assist.py` | chat_completions / native |
| **Gemini AI Studio native** | `agent/gemini_native_adapter.py` | gemini_native |
| **Vercel ai-gateway** | pricing + dynamic discovery | chat_completions |
| **LM Studio** (promoted to first-class provider) | live `/models`, doctor checks | chat_completions |
| **GMI Cloud** | multi-model direct API | chat_completions |
| **Azure AI Foundry** | auto-detect (`hermes_cli/azure_detect.py`) | chat_completions |
| **MiniMax OAuth** | PKCE device-code (ported from OpenClaw) | chat_completions |
| **Tencent Tokenhub** | — | chat_completions |
| **HuggingFace Inference** | — | chat_completions |

All of the above exist in the form `plugins/model-providers/<name>/`; they can be overridden by user plugins at `$HERMES_HOME/plugins/model-providers/<name>/`.

---


## Overview

> **Note**: This page covers the collaboration of **multiple modules**, not just `agent/smart_model_routing.py`. `smart_model_routing.py` itself is only a lightweight heuristic module of about 195 lines, responsible for cheap/strong message routing (deciding whether to handle the current message with the cheap model or the strong model). The broader model infrastructure discussed on this page — metadata resolution, context-length detection, and the model-switching pipeline — is distributed across the following four core modules.

Smart Model Routing is the Hermes Agent's **model metadata resolution and automatic context-length detection** system, composed of four core modules:

| Module | Source (measured on v0.12.0) | Responsibility |
|---|---|---|
| **model_metadata.py** | ~1827 lines | Context-length detection, endpoint probing, token estimation |
| **models_dev.py** | 25KB/781 lines | models.dev 4000+ model database integration |
| **model_switch.py** | 32KB/927 lines | Model-switching pipeline (alias resolution → credentials → metadata) |
| **model_normalize.py** | external module | Model name normalization across providers |

> **v0.12.0 (2026-05-05) changes**: The new `providers/` package becomes the **single source of truth** for provider metadata. The `agent/model_metadata.py::_URL_TO_PROVIDER` reverse mapping, `hermes_cli/models.py::CANONICAL_PROVIDERS`, `hermes_cli/auth.PROVIDER_REGISTRY`, `hermes_cli/doctor.py /models health check`, and `hermes_cli/runtime_provider.py` URL fallback are all now fed from `providers.list_providers()` / `get_provider_profile().get_hostname()`. The 29 bundled `plugins/model-providers/<name>/` directories register 33 `ProviderProfile`s in total (gemini/kimi-coding/opencode-zen each have 2, minimax has 3, including minimax_oauth). The `model_switch.py` picker also filters by configured credentials via the new `list_picker_providers()` (`60235db`). See [[provider-transport-architecture]] and the changelog `2026-05-05-update`.

Core idea: **a 10-tier context-length resolution chain + the models.dev 4000+ model database + automatic local-server probing.**

## Architectural Principles

### Context-Length Resolution Chain (10 tiers)

```python
def get_model_context_length(model, base_url, api_key, config_context_length, provider):
    """
    0. Explicit config override → the user knows best
    1. Persistent cache (model@base_url probed previously)
    2. Active endpoint metadata (/models endpoint, custom endpoints only)
    3. Local server query (Ollama/LM Studio/vLLM/llama.cpp)
    4. Anthropic /v1/models API (API Key only, not OAuth)
    5. models.dev registry (provider-aware, including Nous suffix matching)
    6. OpenRouter live API metadata
    7. Hardcoded defaults (fuzzy match, longest key first)
    8. Local server last attempt
    9. Default fallback: 128K
    """
```

**Design philosophy**: from most precise to most lenient; only when a tier fails does it proceed to the next.

### Nous Portal as the Authoritative Source for Model Metadata (#24502)

For Nous Portal models, `_resolve_nous_context_length()` now treats the **Portal's `/v1/models` live response as the authoritative source** (`source == "portal"`), rather than first going through the OpenRouter cached catalog:

```python
def _resolve_nous_context_length(model, base_url, api_key):
    """
    1. Portal /v1/models live response → authoritative (source="portal")
       e.g., qwen3.6-plus, where Portal correctly gives 262144
    2. Only when Portal does not list the model does it fall back to the OpenRouter catalog (with suffix/version matching)
    """
```

Key behaviors:
- **Only Portal-derived values are persisted to the disk cache** (written to disk only when `source == "portal"`). Caching an OR-fallback value would "freeze" the wrong number on the first Portal failure.
- Nous Portal models **bypass the persistent cache** and query Portal directly (an in-memory 300s endpoint-metadata cache keeps the overhead controlled); when Portal is unreachable, the disk file is not touched.
- Companion #24509 "union paid recs from nous portal with static list": the paid recommended model list is the union of the Nous Portal and the static list (`hermes_cli/models.py`).

### Unified Client Tag for Nous Portal (#24779)

Every request Hermes sends to the Nous Portal now carries the same `client=hermes-client-v<__version__>` tag (e.g., `client=hermes-client-v0.13.0` for this version), with the value taken live from `hermes_cli.__version__`; the release script's regex bump keeps it aligned on every release. The logic is centralized in `agent/portal_tags.py`, wired into all four call sites (including `NousProfile.build_extra_body`, which covers every chat completion in the main agent loop).

### Automatic Local-Server Probing

```python
def detect_local_server_type(base_url):
    """
    Probe order:
    1. LM Studio → /api/v1/models (most specific)
    2. Ollama → /api/tags (verify the response contains "models")
    3. llama.cpp → /v1/props or /props (check default_generation_settings)
    4. vLLM → /version (check the "version" field)
    """
```

Each server type has a different way of obtaining metadata:

| Server | Endpoint | Context-length source |
|---|---|---|
| Ollama | /api/show | model_info.context_length or the num_ctx parameter |
| LM Studio | /api/v1/models | loaded_instances.config.context_length |
| vLLM | /v1/models/{model} | max_model_len |
| llama.cpp | /v1/props | n_ctx (the actually allocated context) |

### Endpoint Metadata Fetching

```python
def fetch_endpoint_model_metadata(base_url, api_key):
    """
    1. Try {base_url}/models and {base_url}/v1/models
    2. Parse each model's context_length, max_completion_tokens, pricing
    3. If it's llama.cpp → additionally query /v1/props for the actual n_ctx
    4. Cache for 5 minutes
    """
```

### Persistent Cache

```python
# Cache key: model@base_url
# The same model name from different providers may have different limits
def save_context_length(model, base_url, length):
    # Write to ~/.hermes/context_length_cache.yaml
    # Format: {context_lengths: {"qwen3@http://localhost:11434/v1": 131072}}
```

### Extracting Context Length from Error Messages

```python
def parse_context_limit_from_error(error_msg):
    """
    Extract the actual context limit from API error messages:
    - "maximum context length is 32768 tokens"
    - "context_length_exceeded: 131072"
    - "250000 tokens > 200000 maximum"
    """
```

## Core Components

### 1. models.dev Integration

```python
# 4000+ models, 109+ providers
# Offline-first: bundled snapshot → disk cache → network fetch → background refresh (60 minutes)

@dataclass
class ModelInfo:
    id: str
    name: str
    family: str
    provider_id: str
    reasoning: bool
    tool_call: bool
    attachment: bool       # vision support
    context_window: int
    max_output: int
    cost_input: float      # per million tokens
    cost_output: float
    cost_cache_read: float
    # ... more fields
```

**Three-tier cache**:
1. **In-memory cache**: 1-hour TTL
2. **Disk cache**: `~/.hermes/models_dev_cache.json`
3. **Network fetch**: `https://models.dev/api.json`

### 2. Model Capability Query

```python
def get_model_capabilities(provider, model) -> ModelCapabilities:
    """
    Returns:
    - supports_tools: whether tool calling is supported
    - supports_vision: whether vision is supported
    - supports_reasoning: whether reasoning is supported
    - context_window: context window
    - max_output_tokens: maximum output
    - model_family: model family
    """
```

### 3. Model-Switching System

```python
def switch_model(raw_input, current_provider, current_model, ...) -> ModelSwitchResult:
    """
    Two paths:
    
    A. --provider given:
       1. Resolve provider → resolve credentials → resolve alias or use as-is
       2. No model → auto-detect from the endpoint
    
    B. --provider not given:
       1. Try the alias on the current provider
       2. Alias exists but the current provider doesn't have it → fall back to other authenticated providers
       3. Aggregator → vendor/model slug conversion
       4. Aggregator catalog search
       5. detect_provider_for_model() as a last resort
       6. Resolve credentials → normalize model name
    """
```

### 4. Alias System

```python
MODEL_ALIASES = {
    "sonnet":  ModelIdentity("anthropic", "claude-sonnet"),
    "opus":    ModelIdentity("anthropic", "claude-opus"),
    "gpt5":    ModelIdentity("openai", "gpt-5"),
    "gemini":  ModelIdentity("google", "gemini"),
    "qwen":    ModelIdentity("qwen", "qwen"),
    # ... 20+ short aliases
}
```

Alias resolution is **dynamic** — it queries the models.dev catalog to find the latest matching model version, rather than being hardcoded.

### 5. Provider Prefix Handling

> **Note**: Since v2026.5+, provider identity/auth/endpoint/quirks are all declared in `ProviderProfile` (the `providers/base.py` ABC) + the `plugins/model-providers/<name>/__init__.py` plugins. Prefix parsing still follows the logic in this section, but metadata queries such as `default_aux_model` / `fallback_models` / `aliases` / `hostname` → provider reverse mapping are all read from the profile. See [[provider-transport-architecture]].

```python
# agent/model_metadata.py — provider prefixes + common aliases (excerpt)
_PROVIDER_PREFIXES = frozenset({
    "openrouter", "nous", "openai-codex", "anthropic", "alibaba",
    "google", "glm", "kimi", "deepseek", "qwen", "novita", "xai-oauth", ...
})

def _strip_provider_prefix(model):
    """
    "local:my-model" → "my-model"
    "qwen3.5:27b" → "qwen3.5:27b"  (preserve the Ollama tag)
    "deepseek:latest" → "deepseek:latest" (preserve the Ollama tag)
    """
```

**Key point**: distinguish between a provider prefix and Ollama's model:tag format.

### 6. Smart Fuzzy Matching

The context-length defaults use **longest-key-first** fuzzy matching:

```python
DEFAULT_CONTEXT_LENGTHS = {
    "claude-sonnet-4.6": 1000000,   # specific version
    "claude": 200000,               # fallback (must come last)
    "gpt-5": 128000,
    "gemini": 1048576,
    "qwen": 131072,
    # ...
}

# Only checks default_model in model (not the reverse)
# Avoids "claude-sonnet-4" incorrectly matching "claude-sonnet-4-6"
```

### 7. Context Probing Downgrade

```python
CONTEXT_PROBE_TIERS = [128_000, 64_000, 32_000, 16_000, 8_000]

def get_next_probe_tier(current_length):
    """Start at 128K and step down on error"""
```

### 8. Token Estimation

```python
def estimate_tokens_rough(text):
    """Rough estimate of ~4 chars/token"""
    return len(text) // 4

def estimate_request_tokens_rough(messages, system_prompt, tools):
    """
    Full request estimation, including:
    - the system prompt
    - the conversation messages
    - tool schemas (50+ tools can reach 20-30K tokens)
    """
```

## Why the Design Is Superior

### Compared to a Hardcoded Approach

| Dimension | Hardcoded | Smart Model Routing |
|---|---|---|
| New model support | Requires code updates | models.dev auto-updates |
| Local servers | Manual configuration | Auto-probes 4 server types |
| Context length | Static dictionary | 10-tier resolution chain (0-9) |
| Credential management | Hardcoded | Resolved via runtime_provider |
| Error recovery | None | Extracts limits from error messages |
| Offline support | None | Bundled snapshot + disk cache |

## Configuration and Operations

### Explicit Override

```yaml
# config.yaml
model:
  context_length: 128000  # directly overrides all detection
```

### Alias Extension

```yaml
# config.yaml
model_aliases:
  qwen:
    model: "qwen3.5:397b"
    provider: custom
    base_url: "https://ollama.com/v1"
```

## Pricing Estimation

```python
# agent/usage_pricing.py

def estimate_usage_cost(model: str, prompt_tokens: int, completion_tokens: int) -> float:
    """Estimate the cost of an API call"""
    pricing = {
        "claude-opus-4.6": {"input": 15.0, "output": 75.0},  # $/MTok
        "claude-sonnet-4": {"input": 3.0, "output": 15.0},
        "gpt-4o": {"input": 2.5, "output": 10.0},
        # ...
    }
    
    prices = pricing.get(model, {"input": 5.0, "output": 15.0})
    input_cost = (prompt_tokens / 1_000_000) * prices["input"]
    output_cost = (completion_tokens / 1_000_000) * prices["output"]
    return input_cost + output_cost
```

## OpenRouter Provider Routing

```python
# Provider preferences
provider_preferences = {}
if self.providers_allowed:
    provider_preferences["order"] = self.providers_allowed
if self.providers_ignored:
    provider_preferences["ignore"] = self.providers_ignored
if self.providers_order:
    provider_preferences["order"] = self.providers_order
if self.provider_sort:
    provider_preferences["sort"] = self.provider_sort

# Send to OpenRouter
extra_body["provider"] = provider_preferences
```

### Provider Sorting Options

```python
# sort options
"sort": "price"       # sort by price
"sort": "throughput"  # sort by throughput
"sort": "latency"     # sort by latency
```

## Metadata Caching

```python
# OpenRouter model metadata cache (1-hour TTL)
_model_metadata_cache: dict = {}
_metadata_cache_time: float = 0
_METADATA_CACHE_TTL = 3600  # 1 hour

def fetch_model_metadata(model: str = None) -> dict:
    """Fetch model metadata (cached)"""
    now = time.time()
    if now - _metadata_cache_time < _METADATA_CACHE_TTL:
        return _model_metadata_cache
    
    # Background thread to pre-warm the cache
    threading.Thread(
        target=lambda: fetch_model_metadata(),
        daemon=True,
    ).start()
```

## Reasoning Model Support

```python
def _supports_reasoning_extra_body(self) -> bool:
    """Determine whether it is safe to send the reasoning extra_body"""
    
    # Direct Nous Portal
    if "nousresearch" in self._base_url_lower:
        return True
    
    # OpenRouter routing
    if "openrouter" not in self._base_url_lower:
        return False
    
    # Model prefixes known to support reasoning
    reasoning_model_prefixes = (
        "deepseek/",
        "anthropic/",
        "openai/",
        "x-ai/",
        "google/gemini-2",
        "qwen/qwen3",
    )
    return any(self.model.lower().startswith(prefix) for prefix in reasoning_model_prefixes)
```

## Session State Tracking

```python
# Cumulative token usage
self.session_prompt_tokens = 0
self.session_completion_tokens = 0
self.session_total_tokens = 0
self.session_api_calls = 0
self.session_input_tokens = 0
self.session_output_tokens = 0
self.session_cache_read_tokens = 0
self.session_cache_write_tokens = 0
self.session_reasoning_tokens = 0
self.session_estimated_cost_usd = 0.0
self.session_cost_status = "unknown"
self.session_cost_source = "none"

def reset_session_state(self):
    """Reset all session-level token counters"""
    self.session_total_tokens = 0
    self.session_input_tokens = 0
    self.session_output_tokens = 0
    # ... reset all counters
    self._user_turn_count = 0
```

## New Providers (v0.10.0, 2026-04-16)

### AWS Bedrock (native Converse API)

Dual-path architecture (`agent/bedrock_adapter.py`, 1098 lines):
- **Claude models** → AnthropicBedrock SDK (preserves prompt caching, thinking budgets)
- **Non-Claude models** → Converse API via boto3 (Nova, DeepSeek, Llama, Mistral)

Features:
- Two authentication modes: IAM credential chain + Bedrock API Key
- `ListFoundationModels` + `ListInferenceProfiles` dynamic model discovery
- Streaming + delta callbacks + guardrails
- `/usage` pricing support for 7 Bedrock models
- `hermes doctor` + `hermes auth` integration

### Google Gemini CLI OAuth

Accesses Gemini through the Cloud Code Assist backend (`cloudcode-pa.googleapis.com`), using the same backend as Google's official `gemini-cli`.

Two new modules (under `agent/`):
- `google_oauth.py` (1048 lines): PKCE Authorization Code flow, cross-process file locking (fcntl POSIX / msvcrt Windows), automatic refresh-token renewal, concurrent-refresh deduplication
- `gemini_cloudcode_adapter.py`: provider registration, model discovery, streaming

Supports the free tier (personal account daily quota) and the paid tier (Standard/Enterprise via GCP project).

### Ollama Cloud

Registered as a built-in provider (on par with gemini, xai, etc.):
- `OLLAMA_API_KEY` environment variable authentication
- Provider aliases: `ollama` → custom (local), `ollama_cloud` → ollama-cloud
- models.dev integration to obtain accurate context lengths
- Dynamic model discovery + disk cache (1-hour TTL)
- Preserves the Ollama `model:tag` format (no normalization)

### MiniMax OAuth

`minimax-oauth` first-class provider, using OAuth browser login (Coding Plan, minimax.io). Registered in `hermes_cli/providers.py` with `auth_type="oauth_external"`, `transport="anthropic_messages"`, and base URL `https://api.minimax.io/anthropic`. Displayed as "MiniMax (OAuth)" in the picker. The auxiliary client groups it into `_ANTHROPIC_COMPAT_PROVIDERS` (alongside `minimax` and `minimax-cn`), with the default model `MiniMax-M2.7-highspeed`.

### xAI Grok OAuth (SuperGrok Subscription)

Adds the `xai-oauth` first-class provider (commit `b62c997`), letting SuperGrok subscription users drive the agent with xAI's OAuth login:

- Registered in `hermes_cli/providers.py` with `transport="codex_responses"`, `auth_type="oauth_external"`, and base URL `https://api.x.ai/v1` (overridable via `XAI_BASE_URL`)
- Aliases: `grok-oauth` / `x-ai-oauth` / `xai-grok-oauth` → `xai-oauth`
- xAI's `/v1/responses` endpoint speaks the OpenAI Responses API, so it goes through `ResponsesApiTransport` / `CodexAuxiliaryClient`
- loopback PKCE authorization flow (`hermes_cli/auth.py` significantly extended)
- Coexists with `xai` (direct API key, Grok models) as a mutually independent provider

### NovitaAI (commit `c76e879`)

Adds the `novita` provider, registered as an aggregator (`is_aggregator=True`) (90+ models, pay-per-use; AI-native cloud: Model API, Agent Sandbox, GPU Cloud):

- `hermes_cli/providers.py` overlay: `transport="openai_chat"`, `base_url_env_var="NOVITA_BASE_URL"`
- Default base URL `https://api.novita.ai/openai/v1`
- Aliases `novita-ai` / `novitaai` → `novita`
- Live pricing: `_fetch_novita_pricing()` reads input/output prices per million tokens from `/v1/models` (supporting live pricing alongside openrouter, nous, ai-gateway)
- As a plugin-style provider, the source is in `plugins/model-providers/novita/`

### Qwen Cloud (formerly Alibaba Cloud, renamed, #24835)

The provider **slug is still `alibaba`** (config.yaml, the `--provider` flag, and the env var `DASHSCOPE_BASE_URL` are unchanged); only the **display name in the picker changed from "Alibaba Cloud" to "Qwen Cloud"**, the description was updated to "Qwen Cloud / DashScope Coding (Qwen + multi-provider)", and it was reordered in the picker. The aliases `qwen` / `dashscope` / `aliyun` / `alibaba-cloud` still resolve to `alibaba`. `alibaba-coding-plan` is a separate provider on the same platform.

### NVIDIA NIM Billing-Origin header (commit `13c3d4b`)

The `nvidia` provider attaches the billing-attribution header `X-BILLING-INVOKE-ORIGIN: HermesAgent` to cloud NIM (`integrate.api.nvidia.com`) traffic (`build_nvidia_nim_headers()` in `agent/auxiliary_client.py`). This header is **gated by host** — it is sent only to cloud NIM endpoints; local/on-prem NIM (customized via `NVIDIA_BASE_URL`) does not get it. Both the main conversation path (`run_agent.py`) and the auxiliary client path are wired up.

### Step Plan (v2026.4.18+)

StepFun's first API-key provider (Step Plan), supporting both international and China-region setups. Discovers models dynamically from `/step_plan/v1/models`, with a hardcoded fallback catalog available offline.

### Vercel AI Gateway (v2026.4.18+)

Adds the `ai-gateway` provider (alias `vercel-ai-gateway`), providing unified access to multiple model vendors through the Vercel AI Gateway:
- Customized model list (`VERCEL_AI_GATEWAY_MODELS` in `hermes_cli/models.py`, OSS first, Kimi K2.5 as the recommended default)
- Live pricing translation (Vercel input/output → prompt/completion format)
- Automatically bumps free Moonshot models to the top of the picker
- Higher provider picker sort priority
- Uses Vercel's deep-link to create the API key

### NovitaAI and xAI Grok OAuth (new providers)

`CANONICAL_PROVIDERS` (`hermes_cli/models.py:925+`) adds two providers:

- `novita` — **NovitaAI** (AI-native cloud: Model API, Agent Sandbox, GPU Cloud). Supports live pricing (`_fetch_novita_pricing`), and has a dedicated context-length branch at `model_metadata.py:1552` — when `provider == "novita"` or the base_url hits `api.novita.ai`, it goes through endpoint probing.
- `xai-oauth` — **xAI Grok OAuth (SuperGrok Subscription)**, accessing Grok models through an xAI subscription OAuth.

In addition, the display label for the `alibaba` slug was renamed from "Alibaba Cloud" to **"Qwen Cloud"** (Qwen Cloud / DashScope Coding), and the aliases `dashscope` / `aliyun` / `qwen` / `alibaba-cloud` still resolve to `alibaba`.

### OpenRouter Tool-Support Filtering (v2026.4.18+)

hermes-agent is a tool-calling-first agent; only models that support `tools` can drive the agent loop. `fetch_openrouter_models()` now filters out models whose `supported_parameters` explicitly does not include `tools` (e.g., image-only, completion-only).

Lenient mode: when `supported_parameters` is missing, it is allowed by default (Nous Portal, private mirrors, and old snapshots may not populate it). Only models that explicitly declare but do not include `tools` are hidden.

### New Providers (v0.12.0, 2026-04-30)

| Provider | Description | Verification |
|----------|------|------|
| **GMI Cloud** | First-class API-key provider, on par with Arcee/Kilocode/Xiaomi | `agent/model_metadata.py:54,374`, `agent/auxiliary_client.py:146-147` |
| **Azure AI Foundry** | Auto-detect + full-chain | `agent/anthropic_adapter.py:545` |
| **LM Studio** | Promoted from a custom-endpoint alias to a native provider: dedicated auth, `hermes doctor` checks, reasoning transport, live `/models` list | `agent/lmstudio_reasoning.py`, `run_agent.py:568,597` |
| **Tencent Tokenhub** | New provider | `agent/model_metadata.py:55`, `agent/auxiliary_client.py:158-160` |

### Remote Model Catalog Manifest (v0.12.0+)

OpenRouter + Nous Portal switch to **remote manifest pulling**, so launching new models no longer requires a release.

### ProviderProfile ABC + Pluginized model-providers (v0.13.0+)

`providers/base.py:39` defines the `ProviderProfile` ABC, and `plugins/model-providers/` houses 20+ providers as pluggable plugins. Third-party providers can be integrated without modifying core.

### New Providers (v0.14.0, 2026-05-16)

| Provider | Description | Verification |
|----------|------|------|
| **xAI Grok SuperGrok OAuth** | Subscribers log in directly to their xAI account to use Grok; no API key/separate billing needed; ships with SSH-to-tunnel remote OAuth docs | `hermes_cli/auth.py:201` `xAI Grok OAuth (SuperGrok Subscription)` |
| **`grok-4.3` context window 1M** | Enables a 1,000,000 token window in conjunction with SuperGrok OAuth | `agent/model_metadata.py:217` |
| **NovitaAI** | Open-source model hosting (Llama/Qwen/DeepSeek) | `agent/model_metadata.py` ("novita-ai", "api.novita.ai") |
| **Codex app-server runtime** | An optional runtime to drive the OpenAI Codex CLI: session reuse, wedged-session retire, OAuth refresh classification | `agent/codex_runtime.py` + `agent/codex_responses_adapter.py` |
| **Alibaba Cloud → Qwen Cloud rename** | UI renamed to match industry naming; old config keys still work | `agent/model_metadata.py`, `agent/agent_runtime_helpers.py` |

### `hermes proxy` — OpenAI-compatible local proxy (v0.14.0+)

`hermes_cli/proxy/cli.py:30,78,102` (`cmd_proxy_start / cmd_proxy_status / cmd_proxy_list_providers`) + `hermes_cli/proxy/server.py` + `hermes_cli/proxy/adapters/xai.py:31`:

Running `hermes proxy` starts an `http://localhost:port` endpoint that is **OpenAI API compatible**, backed by any OAuth provider (Claude Pro / ChatGPT Pro / SuperGrok). **Codex CLI / Aider / Cline / Continue can reuse your subscription directly.**

### OpenRouter Pareto Code Router + `min_coding_score` (v0.14.0+)

`cli.py` parses the config, `agent/chat_completion_helpers.py` emits the routing, and `tests/providers/test_provider_profiles.py:106` verifies:

The OpenRouter Pareto router automatically picks "the cheapest model that meets the quality floor". `min_coding_score` applies this threshold specifically to coding tasks, **spending less on top-tier models**.

### Tool Gateway (Nous subscription-based tool gateway)

Routes API calls for tools such as web search, TTS, browser, and image generation to a unified gateway hosted by Nous, so users don't need to bring their own API keys for each vendor:

```yaml
# config.yaml — opt in per tool category
web:
  use_gateway: true
tts:
  use_gateway: true
image_gen:
  use_gateway: true
browser:
  use_gateway: true
```

- `managed_nous_tools_enabled()` checks Nous login status + subscription tier
- `prefers_gateway(section)` is a shared helper function used uniformly across the 4 tool runtimes
- `hermes model` interactive flow: after Nous login, it displays the list of available tools, and the user chooses to enable all / only the unconfigured ones / skip
- Free-tier users see an upgrade prompt

## New Providers (2026-05)

### xAI Grok OAuth

Adds the provider id `xai-oauth`, display name "xAI Grok OAuth (SuperGrok Subscription)". Authenticates via OAuth through the issuer `https://auth.x.ai`, using PKCE loopback callback `127.0.0.1:56121/callback`. Aliases: `grok-oauth`, `x-ai-oauth`, `xai-grok-oauth`. Independent of the API-Key-based `xai` provider (`hermes_cli/auth.py:115-133,199-203`). SuperGrok / X Premium+ subscribers can call Grok models directly via their subscription.

### Azure Foundry — Microsoft Entra ID authentication

Adds `agent/azure_identity_adapter.py`, providing **keyless authentication** for Azure Foundry. It obtains tokens through the `DefaultAzureCredential` chain of the `azure-identity` SDK, activated by `model.auth_mode = entra_id`. `build_token_provider()` returns a zero-argument callable that the OpenAI SDK invokes on every request (transparent refresh), without persisting the JWT to `auth.json`. The scope defaults to the Foundry inference audience documented by Microsoft, and can be overridden via `model.entra.scope`. `azure-identity` is imported lazily only when `entra_id` is selected.

### NVIDIA NIM Billing-Origin header

`build_nvidia_nim_headers()` (`agent/auxiliary_client.py:380-384`) attaches the cloud attribution header (`X-BILLING-INVOKE-ORIGIN: HermesAgent`) to `integrate.api.nvidia.com` traffic, used to mark the billing origin of NVIDIA NIM calls.

## `config.yaml` `model.provider` as the single source of truth (2026-05-23, `e42fcc5`, #31222)

`gateway/run.py:_resolve_runtime_agent_kwargs`: removes the early branch that read the provider from the `HERMES_INFERENCE_PROVIDER` env.

**Before**: `HERMES_INFERENCE_PROVIDER` env could silently override `config.yaml model.provider`, and when entering from the gateway path it could even bypass config.yaml entirely — a source of behavior drift.

**After**: the gateway goes through the single entry point `resolve_runtime_provider()` (with no `requested` override), and `config.yaml model.provider` is the sole authority. Policy: **"if it's not a secret, it goes in config.yaml"** — env stores only credentials, behavior config goes in yaml.

The docs were updated accordingly in 11 places, including `website/docs/reference/environment-variables.md`, `website/docs/reference/cli-commands.md`, `website/docs/guides/minimax-oauth.md`, and `website/docs/guides/xai-grok-oauth.md`.

## 2026-05-31 Increment — Model picker UX trio

### 1. Merge multi-endpoint providers into a single row (#35227, `93e6a05ef`)

- Before: the same provider across multiple endpoints (e.g., Nous Portal vs. direct OpenAI vs. OpenRouter all running GPT-5) occupied multiple rows, making the picker look duplicated.
- Change: merge into a single row + a submenu to select the endpoint. `hermes model` explicitly shows "Provider: openai (3 endpoints)", and drilling in after selection lists the endpoints.

### 2. catalog TTL 24h → 1h (#35756, `e1293bde4`)

`feat(models): refresh model catalog hourly instead of daily`:

- The disk cache TTL in `hermes_cli/model_catalog.py` dropped from 24h to **1h**.
- A newly published `model-catalog.json` (CDN-served) enters the picker within an hour, so users no longer have to wait a day or manually run `hermes model refresh`.
- When the cache is older than 1h, the picker auto-refetches on the next `hermes model` / `/model`; a younger cache still hits local (avoiding a CDN round-trip on every picker invocation).

### 3. deepseek-v4-flash + grouping by maker (#35659, `50db2d9c1`)

- `deepseek/deepseek-v4-flash` enters the **curated lists** of OpenRouter + Nous Portal (previously only in the native deepseek provider catalog).
- "trim variants" — remove redundant sub-models (the curated list only includes the mainstays; advanced users use the full `hermes model search`).
- The curated lists are rendered grouped by maker (OpenAI / Anthropic / DeepSeek / Mistral / xAI / others), with the picker header showing the group label.

### 4. mirror test cleanup (`7b0915037`)

`test: remove low-value model-catalog mirror tests`:

- Removes the "mirror" tests that merely copy constants (e.g., "assert that 'glm-5' is still in `provider_model_ids('zai')`") — such tests don't verify logic, they only restate the current value; they false-alarm on every model add/remove, effectively maintaining two copies of the catalog.
- Keeps the **behavior** tests (parsing, fallback, context-length derivation).

---

## Relationship to Other Systems

- [[provider-transport-architecture]] — ProviderProfile drives the single transport path
- [[context-compressor-architecture]] — Uses get_model_context_length() to determine the context limit
- [[prompt-caching-optimization]] — Cache cost information comes from models.dev; the 1h prefix-cache strategy is tightly coupled with model routing
- [[auxiliary-client-architecture]] — Auxiliary models resolve context length via models.dev
- [[provider-transport-architecture]] — The api_mode returned by provider plugins decides which transport to use
