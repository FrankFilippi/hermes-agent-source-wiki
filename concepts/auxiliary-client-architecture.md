---
title: Auxiliary Client Architecture
created: 2026-04-08
updated: 2026-05-31
type: concept
tags: [architecture, module, component, agent, tool, streaming-saga, anthropic-thinking]
sources: [agent/auxiliary_client.py, providers/base.py, agent/conversation_loop.py]
---

# Auxiliary Client — Architecture

## Overview

The Auxiliary Client lives in `agent/auxiliary_client.py` (about 225KB / 5286 lines) and is Hermes Agent's **auxiliary LLM client router**. It provides a unified provider-resolution and invocation interface for all LLM tasks that are not the main conversation (context compression, session-search summarization, vision analysis, web extraction, skill-snapshot generation, etc.).

Core idea: **all auxiliary tasks share the same provider-resolution chain, avoiding each consumer re-implementing its own fallback logic.**

> **v0.12.0 (2026-05-05) change**: auxiliary-model lookup now **reads `ProviderProfile.default_aux_model` first** (`agent/auxiliary_client.py:228`), and only falls back to the legacy hardcoded dict `_API_KEY_PROVIDER_AUX_MODELS_FALLBACK` when the profile is missing or the field is empty. New providers should always set profile.default_aux_model via `plugins/model-providers/<name>/__init__.py`, and no longer add to the fallback dict. See [[provider-transport-architecture]] and changelog `2026-05-05-update`.

## Architecture Rationale

### Design Goals

Auxiliary tasks differ from the main conversation:
- **Cost-sensitive**: no need for the most expensive model; fast and cheap is enough
- **High reliability requirement**: a feature cannot become unavailable just because one provider is out of credit
- **Multimodal needs**: some tasks require vision capabilities
- **Async support**: tasks like web extraction require async

The Auxiliary Client solves these via **multi-layer provider resolution + automatic downgrade + client caching**.

### Provider-Resolution Chain (auto mode)

`_resolve_auto()` has two steps:

```
Step 1: non-aggregator main provider → use the main model credentials directly
        (when main_provider is not in {"openrouter", "nous"})

Step 2: go through the _get_provider_chain() downgrade chain (in order):
  1. ("openrouter",   _try_openrouter)        OPENROUTER_API_KEY
  2. ("nous",         _try_nous)              ~/.hermes/auth.json active provider
  3. ("local/custom", _try_custom_endpoint)   config.yaml model.base_url + key
  4. ("api-key",      _resolve_api_key_provider)  direct API-key provider
                                              (DeepSeek/Alibaba/ZAI/Kimi/MiniMax etc.)
  → all fail → None (feature unavailable)
```

**Key design**: if the user's main provider is a non-aggregator like Alibaba, DeepSeek, or ZAI, Step 1 will **use the main provider's credentials directly**, with no extra OpenRouter key required. This greatly lowers the barrier to use.

**`openai-codex` is deliberately not in `_get_provider_chain()`**: the ChatGPT-account Codex endpoint accepts only an ever-changing, undisclosed model allow-list, and falling back to it with a guessed model ID has a high failure rate. Codex is used only when the user's main provider *is itself* `openai-codex` (Step 1), or when the caller explicitly requests it with a model.

### Unhealthy-Provider Cache

When an auxiliary provider returns HTTP 402 (out of quota), `_mark_provider_unhealthy()` marks it unhealthy for `_AUX_UNHEALTHY_TTL_SECONDS` (600 seconds). Both Step 2 of `_resolve_auto()` and `_try_payment_fallback()` consult `_is_provider_unhealthy()` and skip it, avoiding wasting an RTT on an already-exhausted provider on every aux call. The cache is process-local only and entries auto-expire (no manual recovery needed after topping up).

## Core Components

### 1. Adapter Layer (Adapter Pattern)

The biggest architectural highlight of the Auxiliary Client is the **adapter pattern** — making all the different API formats uniformly present as the `client.chat.completions.create()` interface.

#### Codex Responses API Adapter

```python
class _CodexCompletionsAdapter:
    """Drop-in shim: accepts chat.completions.create() kwargs and
    routes them to the Codex Responses streaming API"""

class CodexAuxiliaryClient:
    """OpenAI-client-compatible wrapper that routes through the Codex Responses API"""
```

**Conversion details**:
- chat.completions `content` format → Responses API `input` format
- `{"type": "text", "text": "..."}` → `{"type": "input_text", "text": "..."}`
- `{"type": "image_url", ...}` → `{"type": "input_image", ...}`
- streaming response → collect output items + text deltas → rebuild the chat.completions format
- supports tool calls (function_call)
- when `get_final_response()` returns empty, backfill from the stream events

#### Anthropic Messages API Adapter

```python
class _AnthropicCompletionsAdapter:
    """OpenAI-client-compatible wrapper built on the native Anthropic client"""
```

Bidirectional conversion is implemented via `build_anthropic_kwargs` and `normalize_anthropic_response` in `agent.anthropic_adapter`.

#### Async Adapters

```python
class _AsyncCodexCompletionsAdapter:
    """Wraps the synchronous adapter via asyncio.to_thread()"""

class AsyncCodexAuxiliaryClient:
    """Async wrapper matching AsyncOpenAI.chat.completions.create()"""
```

### 2. Central Router (resolve_provider_client)

```python
def resolve_provider_client(
    provider: str,          # "openrouter", "nous", "openai-codex", "auto"...
    model: str = None,      # model override
    async_mode: bool = False,
    raw_codex: bool = False,
    explicit_base_url: str = None,
    explicit_api_key: str = None,
) -> Tuple[client, resolved_model]:
```

**Single entry point**: all auxiliary consumers should obtain a client via this function or a public helper, and must not look up auth environment variables ad hoc.

### 3. Auto-Detection (_resolve_auto)

```python
def _resolve_auto():
    # Step 1: non-aggregator main provider → use the main model directly
    main_provider = _read_main_provider()
    if main_provider not in {"openrouter", "nous"}:
        client, resolved = resolve_provider_client(main_provider, main_model)
        if client: return client, resolved
    
    # Step 2: aggregator / downgrade chain
    for label, try_fn in _get_provider_chain():
        client, model = try_fn()
        if client: return client, model
```

**Advantage**: use the main provider first (reducing extra configuration), then go through the downgrade chain (ensuring reliability).

### 4. Task-Level Configuration System

```python
def _resolve_task_provider_model(task, provider, model, base_url, api_key):
    """
    Priority:
      1. explicit arguments (provider/model/base_url/api_key)
      2. environment-variable overrides (AUXILIARY_{TASK}_*, CONTEXT_{TASK}_*)
      3. config file (auxiliary.{task}.* or compression.*)
      4. "auto" (full auto-detection chain)
    """
```

**Flexibility**: each task can independently configure provider, model, base_url, and api_key.

### 5. Client Caching and Event-Loop Management

```python
_client_cache: Dict[tuple, tuple] = {}
_client_cache_lock = threading.Lock()
```

**Caching strategy**:
- Key: `(provider, async_mode, base_url, api_key, loop_id)`
- Async clients include the **event-loop ID**, preventing cross-loop reuse from causing deadlocks
- When a closed loop is detected, stale cache entries are cleaned up automatically

**Event-loop safety guards**:
```python
def neuter_async_httpx_del():
    """Disables the aclose() scheduling in AsyncHttpxClientWrapper.__del__
    
    When an AsyncOpenAI client is GC'd, __del__ schedules aclose() on
    prompt_toolkit's event loop, but the underlying TCP transport is bound
    to a different loop, causing RuntimeError("Event loop is closed")
    """
    AsyncHttpxClientWrapper.__del__ = lambda self: None

def cleanup_stale_async_clients():
    """Cleans up stale async clients after each agent loop"""
    
def shutdown_cached_clients():
    """Cleans up all cached clients before CLI shutdown"""
```

This is the key code by which Hermes Agent solves the **prompt_toolkit + async OpenAI SDK** compatibility problem.

### 6. Layered Fallback: Config Chain + Main-Agent Safety Net + Payment/Rate-Limit/Connection Downgrade

Failure recovery for auxiliary calls breaks down into three classes of failure signal × two fallback paths:

**Failure signals**:
- `_is_payment_error(exc)` — HTTP 402, 429 / no status code but carrying `credits`, `insufficient funds`, `can only afford`, `billing`, `payment required`, plus the daily-quota keywords of Bedrock / Vertex AI (`quota exceeded`, `too many tokens per day`, `resource exhausted`, etc. — a daily-token-quota exhaustion is semantically equivalent to credit exhaustion)
- `_is_rate_limit_error(exc)` — rate limited (429)
- `_is_connection_error(exc)` — connection/timeout (afterward also `_evict_cached_client_instance(client)` to drop the dirty client)

**Fallback paths** (inside `call_llm` / `acall_llm`):

```
should_fallback trigger conditions:
    resolved_provider == "auto"
    OR _is_payment_error(first_err)       # a capacity error bypasses the explicit-provider gate
    OR _is_connection_error(first_err)

is_auto:                                  # auto user
    → _try_payment_fallback(resolved_provider, task, reason)
      (walk _get_provider_chain() to find the next healthy provider)

explicit-provider:                        # user configured a specific aux provider
    → 1. _try_configured_fallback_chain(task, ..., reason)
         read the auxiliary.<task>.fallback_chain list and try in order
         (each entry: {provider, model?, base_url?, api_key?})
    → 2. _try_main_agent_model_fallback(failed_provider, task, reason)
         the last safety net — use the main agent's provider + model
         (skipping main_provider == failed_provider and unhealthy providers)

all exhausted → one user-visible warning + re-raise the original error
```

`_try_main_agent_model_fallback`'s label is `main-agent(<provider>)`; it only serves as a last resort in explicit-aux-provider mode (auto mode does not need it — its Step 1 is already the main agent model). On hitting a payment error, it also marks that provider unhealthy for 600 seconds via `_mark_provider_unhealthy()`, and subsequent aux calls bypass it.

**Example config chain in `config.yaml`**:

```yaml
auxiliary:
  compression:
    provider: anthropic
    model: claude-haiku-4-5
    fallback_chain:
      - { provider: openrouter, model: google/gemini-3-flash-preview }
      - { provider: nous }
      - { provider: deepseek, model: deepseek-chat }
```

In addition, there is a parameter-level fallback: when the `max_tokens` parameter is rejected by a reasoning model, it automatically retries with `max_completion_tokens`.

### 7. Integration with ProviderProfile

Aux default-model resolution reads `ProviderProfile.default_aux_model` first, and only falls back to the `_API_KEY_PROVIDER_AUX_MODELS_FALLBACK` dict (kept for compatibility with providers not yet migrated to a profile) when not found. A new provider should set `default_aux_model` directly on its `ProviderProfile` — no need to touch auxiliary_client. The transport-selection path also reuses the main agent's `get_transport()` (`agent/transports/__init__.py`), see call sites `auxiliary_client.py:975 / 1019`, avoiding protocol-adaptation code drift.

### 8. Public API

| Function | Purpose |
|---|---|
| `get_text_auxiliary_client(task)` | Get the synchronous client for a text task |
| `get_async_text_auxiliary_client(task)` | Get the asynchronous client for a text task |
| `call_llm(task, messages, ...)` | Central synchronous LLM-call entry point (includes layered fallback) |
| `async_call_llm(task, messages, ...)` | Central asynchronous LLM-call entry point (includes layered fallback) |
| `extract_content_or_reasoning(response)` | Extract the response content, with support for reasoning models |
| `get_available_vision_backends()` | Get the list of currently available vision backends |
| `get_auxiliary_extra_body()` | Get the provider-specific extra_body |
| `auxiliary_max_tokens_param(value)` | Return the correct max-tokens parameter name |

## Design Advantages

### Compared with a Decentralized Approach

| Dimension | Decentralized (each consumer implements its own) | Auxiliary Client (centralized) |
|---|---|---|
| Auth logic | Each file reads env/config on its own | Resolve once, use everywhere |
| Fallback | Each consumer implements its own | Unified downgrade chain |
| Payment downgrade | Usually missing | Auto-detect + switch |
| Client caching | Connections recreated repeatedly | Shared cache, less overhead |
| Event-loop safety | Easy to overlook | Centrally managed |
| New-provider onboarding | Need to change N files | Just add one try_* function |

### Advantages of the Adapter Pattern

- **Zero awareness for callers**: context_compressor, web_tools, and session_search all just call `client.chat.completions.create()` and need not know whether the underlying API is Chat Completions, the Responses API, or the Messages API
- **Testability**: each adapter can be tested independently
- **Extensibility**: a new API format only needs one more adapter class

## Configuration and Operation

### config.yaml Configuration

```yaml
auxiliary:
  compression:
    provider: auto        # or openrouter, nous, custom, anthropic, deepseek, ...
    model: gemini-3-flash
    timeout: 30
    # optional: ordered fallback chain on failure (only effective when provider != "auto")
    fallback_chain:
      - { provider: openrouter, model: google/gemini-3-flash-preview }
      - { provider: nous }
  vision:
    provider: auto
    model: claude-haiku-4-5
  web_extract:
    provider: openrouter
    model: google/gemini-3-flash-preview
    api_key: sk-xxx
    base_url: https://custom-endpoint.com/v1
  curator:                # since v0.12.0: Curator is unified under auxiliary
    provider: auto
    model: claude-haiku-4-5
  prompt_caching:         # v0.12.0+
    cache_ttl: 5m         # or 1h (cost-vs-warmth tradeoff)
```

### Curator Unified Under `auxiliary.curator` (v0.12.0+)

`agent/curator.py:1606-1614`, `hermes_cli/config.py:3895`: Curator is no longer an independent config namespace, but an auxiliary task on par with compression/vision/web_extract. Pick the model Curator uses from `hermes model`, and manage it from the dashboard. See [[skills-system-architecture]].

### prompt_caching Also Unified Under auxiliary (v0.12.0+)

`auxiliary.prompt_caching.cache_ttl` defaults to `"5m"`, with `"1h"` as an option (`agent/prompt_caching.py:51`, `agent/agent_init.py:475-485`). See [[prompt-caching-optimization]].

### Environment-Variable Overrides

```bash
# set the provider for a specific task
export AUXILIARY_VISION_PROVIDER=anthropic
export AUXILIARY_COMPRESSION_MODEL=claude-haiku-4-5
export AUXILIARY_WEB_EXTRACT_BASE_URL=https://my-endpoint/v1
export AUXILIARY_WEB_EXTRACT_API_KEY=sk-xxx
```

### Plugin Registration of a New Auxiliary Task Slot (2026-05-24, `e752c94`)

`hermes_cli/plugins.py:825 PluginContext.register_auxiliary_task(key, ...)` lets a plugin declare its own auxiliary task slot without touching the core. See [[hook-system-architecture]] "v2026.5.x plugin enhancements → `ctx.register_auxiliary_task()`".

At gateway startup:

```python
# gateway/run.py:780-820 _resolve_runtime_agent_kwargs
_aux_bridged_keys = {"vision", "web_extract", "approval"}
try:
    from hermes_cli.plugins import get_plugin_auxiliary_tasks
    for _entry in get_plugin_auxiliary_tasks():
        _aux_bridged_keys.add(_entry["key"])
except Exception:
    pass

for _task_key in _aux_bridged_keys:
    _task_cfg = _auxiliary_cfg.get(_task_key, {})
    # ... bridge provider/model/base_url/api_key to AUXILIARY_<KEY>_*
```

`get_plugin_auxiliary_tasks()` (`hermes_cli/plugins.py:1668`) aggregates the task entries registered by all plugins and bridges them uniformly in a loop, avoiding each plugin forking the core.

### Viewing Available Vision Backends

```python
from agent.auxiliary_client import get_available_vision_backends
print(get_available_vision_backends())
# output: ['openrouter', 'nous', 'anthropic'] (depends on configuration)
```

## v0.14 Increment — Codex Responses API Fix Cluster (2026-05-27 wave)

> Codex is the internal SDK integration of the OpenAI Responses API (not Chat Completions). Judging from the 11 codex sub-fixes merged in a single day, this wave turned the Codex adapter from "fails easily" into "enters a graceful path on failure."

Mainline progress: switched from the SDK `responses.stream()` helper to consuming events directly, letting the three failure classes — partial / null output / large prefill / encrypted_content — all enter a graceful path at the adapter layer, no longer escalating to a failure of the entire turn.

| Commit | Fix |
|--------|------|
| `cb38ce2` | **refactor(codex): drop SDK `responses.stream()` helper; consume events directly (#33042)** — switch to direct event consumption |
| `e8955f2` | **fix(codex): drop dead model slugs that HTTP 400 on ChatGPT Pro (#33424)** — model-catalog cleanup |
| `fc47b72` | **fix(codex): omit `tools` key from Codex Responses kwargs when no tools registered** — an empty tools key triggers an API rejection |
| `283bb81` | **fix(agent): tolerate large codex stream prefill** |
| `486d632` | **fix(auxiliary): coerce `None final.output` to empty list in Codex aux adapter** |
| `69dfcdc` | **fix(auth): codex chat path falls back to `credential_pool` when singleton is empty** |
| `f1422ff` | **fix(gateway): classify Codex 429 quota as rate-limit, not missing credentials** — error-classification fix |
| `2bbd534` | **fix(cli): sync `credential_pool` on Codex re-auth** |
| `9c69204` | **fix(codex_responses_adapter): drop foreign-issuer reasoning on replay** |
| `b1a46b3` | **fix(codex): drop transient `rs_tmp` reasoning replay state** |
| `4243b6d` | **fix(codex): update silent-hang workaround hint** |
| `b6ca56f` | **fix(codex-responses): gracefully recover from `invalid_encrypted_content` (salvage #10144, #33035)** |
| `43a3f11` | **fix(agent): recover Codex streams with null output** |
| `bba5097` | **fix: parse Codex image generation SSE directly** |

### Provider-Fallback Credential-Pool Isolation (2026-05-27)

- `2e18160` **fix(agent): isolate credential pool on provider fallback** — when a fallback triggers, no longer leak the credential pool to an unintended provider
- `414a5bc` **fix(auth): fall back to global auth.json in `_load_provider_state`**
- `c6a992e` **fix(security): derive `<VENDOR>_API_KEY` from host as final credential fallback**

### switch_model Failure Rollback (2026-05-27)

- `f0de3cd` **fix(agent): roll back `switch_model()` state when client rebuild fails (#33228)** — on a model switch, a client-rebuild exception no longer leaves the agent stuck in a half-switched state

### Auxiliary Unified Main-Model Fallback (2026-05-25 wave, already synced last time)

`auxiliary_client.py` wires main-model fallback into each of the vision / web_extract / compression tasks — see [[2026-05-25-update]].

## v0.15.1 Maintenance-Window Increment (2026-05-31, hermes `eb3cf9750`)

### 1. Cumulative-Resend Tool-Argument Fix → Reverted 6h Later (streaming saga)

**Round 1 — `ca03486b6 fix(streaming): stop duplicating tool-call args from cumulative-resend providers (#35718)`**:

- DeepSeek / Baidu Qianfan stream tool-calls are **not in delta mode**: each chunk resends the **complete args so far**, not a new fragment.
- The generic stream accumulator blindly `+=` concatenates `{"x":` + `{"x":1}` into `{"x":{"x":1}`, json.loads fails and it is wiped to `{}`.
- Fix: add a cumulative-resend latch per slot — when a delta is a strict superset of prev (`len(_new) > len(_prev)` and `_new.startswith(_prev)`) it triggers, replacing rather than appending the new cumulative value.

**Round 2 — `2b5268f71 revert: drop cumulative-resend tool-arg heuristic from shared streaming path (#35718) (#35860)` (6h later)**:

- The latch false-fires on a normal provider's delta: some deltas also **happen to satisfy** `startswith` (e.g. first send `{"x":1`, then send `{"x":1, "y":2}` — the second is both a delta extension and a superset of the first).
- Misjudging a normal increment as a cumulative resend instead **drops data**.
- → The shared streaming path carries no cumulative-resend heuristic; the DeepSeek / Qianfan fix needs a separate **provider-local branch**.

**Lesson**: a heuristic decision on a polymorphic stream protocol must be either 100% accurate or not done at all.

### 2. Anthropic thinking-signature Demoted After orphan-strip (`64628ea89`)

`fix(anthropic): demote dead thinking signature when orphan-strip mutates the latest turn`:

- Claude 4.6+ (including Opus 4.8) extended-thinking models also output a **signed `thinking` block** when the assistant turn simultaneously carries **parallel `tool_use` blocks**. The Anthropic server validates this signature against the **entire original turn content**.
- When orphan-strip (stripping `tool_use` blocks with no paired `tool_result`) rewrites the **latest turn**, the original signature becomes invalid because the validation hash changes.
- Fix: after detecting that orphan-strip mutated the latest turn, demote the thinking block from "signed thinking" to a **plain text block** (preserve the content, drop the signature field). It no longer rejects the whole turn due to signature-validation failure.

[[provider-transport-architecture]]'s Anthropic transport passes through this normalization layer.

### 3. Auxiliary LLM No Longer Caps max_tokens by Default (`2062a8400`, #34530/#34845)

`fix(auxiliary): stop capping output with max_tokens by default`:

- The default `max_tokens` cap caused long outputs like summary / vision / web_extract to be truncated.
- Change: do not cap by default; the user can set it explicitly in config.

### 4. Custom-Provider Auxiliary Routing (`40fcb9658` + `622e53437`)

`fix(auxiliary): pass base_url/api_key/api_mode through set_runtime_main for custom providers`:

- When the user configures `custom:openclaw-router`, `set_runtime_main()` only stored provider + model into process-local globals.
- When auxiliary_client resolves, it cannot get base_url / api_key / api_mode → it falls to the default provider endpoint and fails.
- Fix: the runtime main state carries the full 4-tuple `(provider, model, base_url, api_key, api_mode)`.
- The e2e test `622e53437` asserts that custom-provider aux resolution routes correctly.

### 5. Agent Outer-Loop Exception Classification (`59b0ea98c` + `fb0ab2764`)

Turn-completion explainer — see [[agent-loop-and-prompt-assembly]] §2026-05-31 increment.

---

## Relationship to Other Systems

- [[provider-transport-architecture]] — auxiliary_client reuses `get_transport()` and `ProviderProfile` (`default_aux_model`)
- [[context-compressor-architecture]] — uses `get_text_auxiliary_client("compression")`
- [[tool-registry-architecture]] — web_tools and browser_tool register through the registry
- [[credential-pool-and-isolation]] — uses `load_pool()` to obtain credentials
- [[prompt-builder-architecture]] — the auxiliary client does not participate in main-conversation prompt construction
- [[model-tools-dispatch]] — model_tools.py handles side tasks via auxiliary_client
