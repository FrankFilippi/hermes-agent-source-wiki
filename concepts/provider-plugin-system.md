---
title: ProviderProfile Plugin System
created: 2026-05-20
updated: 2026-05-20
type: concept
tags: [provider, transport, plugin, model-routing]
source_files:
  - providers/base.py
  - providers/__init__.py
  - plugins/model-providers/
  - plugins/model-providers/README.md
verified_against: hermes-agent HEAD (2026-05-20)
---

# ProviderProfile Plugin System (since v0.13.0)

Hermes used to scatter each provider's "quirks" across if/elif branches in `run_agent.py`, `agent/auxiliary_client.py`, and `agent/model_metadata.py`. In v0.13.0, the `ProviderProfile` ABC + the `plugins/model-providers/` plugin directory **consolidate them into declarative data classes**.

This is the sister page of [[provider-transport-architecture]] —

- **Transport**: responsible for the data path (convert_messages → convert_tools → build_kwargs → normalize_response), few and stable, 4 built-in.
- **ProviderProfile**: declaratively describes the differences of a given provider, many and frequently added/removed, **pure data**.

```
┌────────────────────────────────────────────────────────────┐
│ AIAgent                                                    │
│    │                                                       │
│    │ get_provider_profile("nvidia") → ProviderProfile      │
│    │ get_transport("chat_completions") → Transport         │
│    │                                                       │
│    │ kwargs = transport.build_kwargs(profile, ...)         │
│    │ resp   = transport.send(...)                          │
│    └ resp   = transport.normalize_response(resp, profile)  │
└────────────────────────────────────────────────────────────┘
```

---

## 1. The `ProviderProfile` ABC

Source: `providers/base.py:39`.

```python
@dataclass
class ProviderProfile:
    # ── Identity ─────────────────────────────────────────
    name: str
    api_mode: str = "chat_completions"   # corresponds to Transport
    aliases: tuple = ()

    # ── Human-readable metadata ───────────────────────────
    display_name: str = ""               # "GMI Cloud"
    description: str = ""                # subtitle
    signup_url: str = ""                 # signup link

    # ── Auth & endpoints ─────────────────────────────────
    env_vars: tuple = ()                 # ("XAI_API_KEY", ...)
    base_url: str = ""
    models_url: str = ""                 # explicit override; if empty, base_url + "/models"
    auth_type: str = "api_key"
        # api_key | oauth_device_code | oauth_external | copilot | aws_sdk
    supports_health_check: bool = True   # whether doctor probes liveness

    # ── Model catalog ─────────────────────────────────────
    fallback_models: tuple = ()          # /model picker fallback (agentic models only)
    hostname: str = ""                   # URL → provider reverse lookup (model_metadata.py)

    # ── Client-level quirks ───────────────────────────────
    default_headers: dict[str, str]

    # ── Request-level quirks ──────────────────────────────
    fixed_temperature: Any = None        # None=pass through, OMIT_TEMPERATURE=do not send
    default_max_tokens: int | None = None
    default_aux_model: str = ""          # default model for auxiliary tasks
```

Hook methods (optionally overridable by subclasses):

```python
def prepare_messages(self, messages) -> list:
    """Called after codex field cleanup / before developer role translation"""
    return messages

def build_extra_body(self, *, session_id=None, **ctx) -> dict:
    """provider-specific extra_body"""
    return {}

def build_api_kwargs_extras(self, *, reasoning_config=None, **ctx):
    """Returns (extra_body_additions, top_level_kwargs)
       The split lets the profile own differences in placement like
       OpenRouter (extra_body.reasoning) vs Kimi (api_kwargs.reasoning_effort)"""
    return {}, {}

def fetch_models(self, *, api_key=None, timeout=8.0) -> list[str] | None:
    """Pull the real available model list from the provider's /models endpoint, return None on failure"""
    ...
```

**Key design**: a profile is **pure data**, **does not construct a client, does not rotate credentials, does not handle streaming**. All of that still lives in `AIAgent`, so a profile is a stateless, serializable description.

---

## 2. Plugin Directory Layout

```
plugins/model-providers/<name>/
├── __init__.py           # calls register_provider(profile) once
└── plugin.yaml           # manifest: name / kind: model-provider / version / description
```

29 built-in (as of HEAD), in alphabetical order:

```
ai-gateway     alibaba        alibaba-coding-plan  anthropic
arcee          azure-foundry  bedrock              copilot
copilot-acp    custom         deepseek             gemini
gmi            huggingface    kilocode             kimi-coding
minimax        nous           novita               nvidia
ollama-cloud   openai-codex   opencode-zen         openrouter
qwen-oauth     stepfun        xai                  xiaomi          zai
```

### User Override

```
$HERMES_HOME/plugins/model-providers/<same-name>/
```

**Overrides the built-in when the name matches** (`register_provider` is last-writer-wins). Allows arbitrary user monkey-patching or replacement of a built-in profile, **without forking the repo**.

### Backward Compatibility

Single-file `providers/*.py` profiles are still discovered by `pkgutil.iter_modules`, so old code in an editable install isn't broken. **Newly written profiles should use the plugin directory layout**.

---

## 3. Discovery Mechanism

Source: `providers/__init__.py`.

```python
def _discover_providers() -> None:
    """Scan two directories:
       1. plugins/model-providers/   (repo built-in)
       2. $HERMES_HOME/plugins/model-providers/  (user override)

       Each __init__.py is imported once via importlib → triggers register_provider()
    """

# Public API:
def get_provider_profile(name: str) -> ProviderProfile | None:
    """Match by name or alias, return None on no match; does not raise"""

def list_providers() -> list[ProviderProfile]:
    """All registered"""
```

**Lazy discovery**: the scan happens only on the first call to `get_provider_profile` or `list_providers`, not at import time — this is also part of the v0.14.0 cold-start −19s improvement.

---

## 4. Example: How to Add a New Provider

```python
# plugins/model-providers/myprov/__init__.py
from providers import register_provider
from providers.base import ProviderProfile

my_provider = ProviderProfile(
    name="my-provider",
    aliases=("myp", "my"),
    display_name="My Provider",
    description="Cheap multi-model API",
    signup_url="https://my-provider.example.com/keys",
    env_vars=("MYP_API_KEY", "MYP_BASE_URL"),
    base_url="https://api.my-provider.example.com/v1",
    default_aux_model="my-cheap-7b",
)

register_provider(my_provider)
```

```yaml
# plugins/model-providers/myprov/plugin.yaml
name: my-provider
kind: model-provider
version: 1.0.0
description: ...
```

That's all it takes:

- `hermes auth add my-provider` works.
- It appears in the `hermes model` picker.
- `hermes doctor` runs a /models liveness check.
- model_metadata reverse-looks-up the hostname.
- The transport is automatically determined by `api_mode="chat_completions"`.

---

## 5. Division of Labor with Transport

| Dimension | Profile | Transport |
|------|---------|-----------|
| Count | 29 built-in + user | 4 built-in (anthropic / chat_completions / bedrock / codex family) |
| Form | dataclass, serializable | class, with IO |
| Holds | provider metadata | data-path methods |
| Growth frequency | High (new providers frequently) | Low (only when a new API protocol is added) |
| Key decision | the `api_mode` field | — |

The `api_mode` string is the key coupling point —

```python
profile = get_provider_profile("nvidia")        # api_mode="chat_completions"
transport = get_transport(profile.api_mode)     # ChatCompletionsTransport()
```

To add a new protocol in the future (e.g. Cohere v2, Mistral le-platforme), you only need to:

- Add a Transport subclass to `agent/transports/`
- Point the profile's `api_mode` at it

---

## 6. Relationship to `agent/model_metadata.py`

The 10-tier context-length resolution chain of `agent/model_metadata.py` ([[smart-model-routing]]) now has `get_provider_profile` as its **first step**:

- profile.hostname → URL reverse lookup
- profile.fetch_models() → real available model list (acts as a short-circuit before hitting models.dev / the OpenRouter manifest / the Nous Portal manifest)

The remote model catalog manifest (v0.12.0) is implemented via the remote manifest of profile.fetch_models: the fetch_models of OpenRouter / Nous Portal now pull the manifest, so **new models are visible without a release**.

---

## 7. Invariants

- A profile is **pure data** — it does not hold a client, does not hold a token, does not handle streaming, does not handle retries.
- `register_provider` is last-writer-wins, user > bundled.
- The disk is scanned only on first resolution (lazy discovery).
- Aliases also participate in matching.
- Any `api_mode` string must correspond to a registered entry in `agent/transports/`, otherwise the transport returns None and the caller takes the legacy fallback.
- Single-file `providers/*.py` profiles are **still supported**, but at lower priority than the plugin directory.

---

## 7.1 OpenCode Go reasoning controls (2026-05-23+)

PR `3589960` + follow-up `70aaa77`: `plugins/model-providers/opencode-zen/__init__.py` +63 lines, exposing OpenCode Go's reasoning controls (e.g. `reasoning_effort`) as provider profile fields. `70aaa77` further aligns the Kimi sub-model reasoning_effort output under the OpenCode Go path to the `KimiProfile` shape — different model branches under the same provider no longer diverge.

171 lines of new tests (`tests/model_providers/test_opencode_go_profile.py`) pin the behavioral contract.

## 8. Verification

```
providers/base.py:39                 class ProviderProfile
providers/base.py:74-80              ProviderProfile.get_hostname()
providers/base.py:90                 prepare_messages
providers/base.py:100                build_extra_body
providers/base.py:113                build_api_kwargs_extras
providers/base.py:130                fetch_models
providers/__init__.py:1-30           design docstring
plugins/model-providers/README.md    user documentation (39 lines + template)
plugins/model-providers/             29 directories
agent/transports/__init__.py:51-68   _discover_transports()
```
