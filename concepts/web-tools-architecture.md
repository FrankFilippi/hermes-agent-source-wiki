---
title: Web Tools Search/Extract Architecture
created: 2026-04-08
updated: 2026-05-20
type: concept
tags: [tool, toolset, architecture, component, web-search, registry]
sources: [tools/web_tools.py, agent/web_search_provider.py, agent/web_search_registry.py, plugins/web/]
---

> **2026-05-29 increment (hermes-agent `689ef5e2`)**: the `web_crawl` tool and each provider's crawl pipeline have been **fully removed** (`chore(web): remove web_crawl tool + provider crawl plumbing`, commit `5e1f793430`, #33824). All descriptions on this page concerning the `web_crawl` tool and crawl backends (Firecrawl `/crawl`, Tavily crawl `instructions`, etc.) are **historical information**; the corresponding code is no longer in HEAD. The web tools have now converged to just **`web_search` + `web_extract`**. See [[2026-05-29-update#5-web_crawl-工具与-provider-crawl-管线全面移除]].
>
> **v2026.5.7 increment**:
>
> - **Per-capability backend selection** (@kshitijk4poor, #20061) — search / extract / browse each independently choose a backend (e.g. SearXNG search + Firecrawl extraction).
> - **New search backends**:
>   - **SearXNG** (@kshitijk4poor, #20823) a native search-only backend, paired with the `searxng-search` optional skill.
>   - **Brave Search** (free tier) (commit `04193cf`).
>   - **DDGS** (DuckDuckGo Search) (commit `04193cf`).
> - Source confirmation: the complete `tools/web_tools.py:129` backend list is `parallel / firecrawl / tavily / exa / searxng / brave-free / ddgs`, and `tools/web_tools.py:142` `("searxng", _has_env("SEARXNG_URL"))` carries the comment "Free-tier backends (searxng / brave-free / ddgs) trail the paid ones so".

# Web Tools — Search/Extract Architecture

## Overview

Web Tools provides **multi-backend web search/extract/crawl** capabilities; all backends expose the same `web_search`, `web_extract`, and `web_crawl` tool interfaces to the Agent.

Core philosophy: **content retrieval before browser automation** — simple information retrieval uses web_search/web_extract (faster, cheaper), and the browser tools are used only when interaction is required.

## v0.13.0+ Split by Capability + Provider Registry

v0.13.0 (@kshitijk4poor PR #20061 / #20823 / #20841) refactored the web tools from a single-backend model into **choosing a backend per capability**:

```yaml
# config.yaml
web:
  search:   searxng     # search only
  extract:  firecrawl   # single-page extraction only
  crawl:    firecrawl   # crawl only
```

`agent/web_search_provider.py` is the ABC, `agent/web_search_registry.py` is the registry, and `plugins/web/<provider>/` is the plugin layout, **completely isomorphic to [[provider-plugin-system]]**.

## Architectural Principles

### Backends

| Backend | Search | Extract | Crawl | Auth |
|---|---|---|---|---|
| **Firecrawl** | ✅ | ✅ | ✅ | API Key or Nous Gateway |
| **Exa** | ✅ | ✅ | ❌ | EXA_API_KEY |
| **Parallel** | ✅ | ✅ | ❌ | PARALLEL_API_KEY |
| **Tavily** | ✅ | ✅ | ✅ | TAVILY_API_KEY |
| **SearXNG** (v0.13.0) | ✅ | ❌ | ❌ | `plugins/web/searxng/`, self-hosted (public instances usable) |
| **xAI Web Search** (post-v0.14.0) | ✅ | — | — | `plugins/web/xai/provider.py` |
| **Brave Free / DDGS** (HEAD) | ✅ | — | — | `plugins/web/brave_free/` + `plugins/web/ddgs/` zero-config backends |

| Method | Default | Description |
|---|---|---|
| `supports_search()` | `True` | Returns True when `search()` is implemented |
| `supports_extract()` | `False` | Returns True when `extract()` is implemented |
| `supports_crawl()` | `False` | Returns True when `crawl()` is implemented |

```python
def search(self, query: str, limit: int = 5) -> Dict[str, Any]: ...
def extract(self, urls: List[str], **kwargs: Any) -> Any: ...
def crawl(self, url: str, **kwargs: Any) -> Any: ...
```

**async-extract semantics**: both `extract()` and `crawl()` **may be declared as `async def`**. The dispatcher detects coroutines via `inspect.iscoroutinefunction()` and `await`s as needed (`tools/web_tools.py:975`, `:1259`). `is_available()` must be a cheap check (env variable / optional dependency / instance URL) and **must not make network calls** — it runs at tool registration and on every `hermes tools` refresh.

### The register_web_search_provider() Facade

Plugins register a provider instance via `PluginContext.register_web_search_provider()` (`hermes_cli/plugins.py:585`); this facade forwards to `agent.web_search_registry.register_provider()`. **Plugins are the only source of web providers** — the old hardcoded picker lines and skiplist have been removed.

### The Seven Provider Plugins

There are currently **8** built-in provider plugins under `plugins/web/` (`kind: backend` in `plugin.yaml`):

| Provider | name | Search | Extract | Crawl | Auth / Dependency |
|---|---|---|---|---|---|
| **Firecrawl** | `firecrawl` | ✅ | ✅ (async) | ✅ (async) | API Key or Nous Tool Gateway |
| **Tavily** | `tavily` | ✅ | ✅ | ✅ | `TAVILY_API_KEY` |
| **Exa** | `exa` | ✅ | ✅ | ❌ | `EXA_API_KEY` |
| **Parallel** | `parallel` | ✅ | ✅ (async) | ❌ | `PARALLEL_API_KEY` |
| **SearXNG** | `searxng` | ✅ | ❌ | ❌ | `SEARXNG_URL` (self-hosted instance) |
| **Brave (Free)** | `brave-free` | ✅ | ❌ | ❌ | `BRAVE_SEARCH_API_KEY` (free tier) |
| **DDGS** | `ddgs` | ✅ | ❌ | ❌ | No key, requires the `ddgs` Python package |
| **xAI Web Search** ✨ | `xai` | ✅ | ❌ | ❌ | Grok OAuth (via `hermes auth`) or `XAI_API_KEY` |

**Newly added xAI Web Search** (commit `a0c0312`, 2026-05-27): `plugins/web/xai/` wires in Grok's agentic web_search tool (Responses API). `plugin.yaml: web-xai` + `provides_web_providers: [xai]`. Docs `43c7a1b` "docs(web-search): document xAI Web Search backend (#29052)".

**Crawl is supported only by Firecrawl and Tavily** (`agent/web_search_registry.py:251`). Note the difference: Tavily's crawl supports natural-language `instructions`; Firecrawl's `/crawl` endpoint does not accept instructions (that is an `/extract` feature), and its plugin logs and discards that parameter (`plugins/web/firecrawl/provider.py:610`).

**Firecrawl integration tag** (`273ff5c`): the Firecrawl client now adds a Hermes integration identifier in the user-agent, used for usage tracking.

### Registry Dispatch Path

The three tool wrappers in `tools/web_tools.py` no longer contain vendor logic; they only do a registry lookup + delegation:

```
web_search_tool   → _get_search_backend() → web_search_registry.get_provider()
                    → fallback get_active_search_provider()  → provider.search()
web_extract_tool  → get_active_extract_provider()        → provider.extract()  [may await]
web_crawl_tool    → get_active_crawl_provider()          → provider.crawl()    [may await]
```

### Active-Backend Resolution

`_resolve()` (`agent/web_search_registry.py:133`) selects the active provider by the following priority:

1. Explicit config `web.<capability>_backend` (`search_backend` / `extract_backend` / `crawl_backend`).
2. Shared fallback `web.backend`.
3. **Single-provider shortcut**: when a capability has exactly one registered provider that is `is_available()`, it is selected directly.
4. **Legacy preference order** (filtered by availability): `firecrawl → parallel → tavily → exa → searxng → brave-free → ddgs`, consistent with the pre-migration `_get_backend()` order — paid backends come first, ensuring an existing paid configuration is not downgraded to the free tier after an upgrade.
5. Otherwise returns `None`, and the tool reports an error to the user and points them to `hermes tools`.

Each step applies capability filtering (`supports_search/extract/crawl`), so configuring a search-only provider (such as `brave-free`) as `web.extract_backend` will correctly fall through to an extract-capable backend. Note: **an explicit config is selected even if `is_available()` is False**, so that the dispatcher can give a precise "X_API_KEY not set" error instead of silently switching.

### Firecrawl Dual-Path Authentication

Firecrawl is the default backend and supports two connection modes (`plugins/web/firecrawl/provider.py:205` `_get_firecrawl_client`):

| Mode | Configuration | Applies to |
|---|---|---|
| **Direct mode** | `FIRECRAWL_API_KEY` / `FIRECRAWL_API_URL` (self-hosted) | All users |
| **Managed Gateway** | Nous Tool Gateway (`FIRECRAWL_GATEWAY_URL` / `TOOL_GATEWAY_*`) | Nous subscribers |

When both are configured, `web.use_gateway: true` prefers the managed Gateway; otherwise direct mode takes precedence (`provider.py:226`). `check_firecrawl_api_key()` returns True when either path is available. The client instance is cached on the `tools.web_tools` module (`_firecrawl_client` / `_firecrawl_client_config`) and reused while the configuration is unchanged.

**Advantage**: Nous subscribers do not need to purchase Firecrawl separately; they share access through the tool-gateway.

## Core Tools

### web_search_tool — Web Search

```python
def web_search_tool(query: str, limit: int = 5) -> str:
```

`limit` is clamped to 1–100. Returns a unified format:
`{"success": true, "data": {"web": [{"title", "url", "description", "position"}]}}`.
All providers' `search()` are synchronous implementations.

### web_extract_tool — URL Content Extraction

```python
async def web_extract_tool(
    urls: List[str],
    format: str = None,            # markdown or html; when None, decided by the provider
    use_llm_processing: bool = True,
    model: Optional[str] = None,
    min_length: int = 5000         # minimum length that triggers LLM processing
) -> str:
```

**Core flow**:
1. Safety checks (secret injection + SSRF `is_safe_url()` + website policy)
2. Backend extraction — the registry-selected provider's `extract()` (synchronous or `await`)
3. LLM smart compression (`process_content_with_llm`)
4. Output trimming + `clean_base64_images()`

### web_crawl_tool — Website Crawling

```python
async def web_crawl_tool(
    url: str,
    instructions: str = None,    # natural-language extraction instructions (only Tavily supports them)
    depth: str = "basic",        # basic or advanced
    use_llm_processing: bool = True,
    model: Optional[str] = None,
    min_length: int = 5000
) -> str:
```

The dispatcher first performs SSRF + website-policy validation on the seed URL, then delegates to `get_active_crawl_provider()`. When there is no crawl-capable provider, the dispatcher falls back to the auxiliary-model summarization path.

## LLM Content Processing Engine

This is the most innovative part of Web Tools — automatically compressing web-page content with an LLM (`process_content_with_llm`, `tools/web_tools.py:320`).

### Processing Strategy

Source constants (`tools/web_tools.py:348`):

```python
MAX_CONTENT_SIZE = 2_000_000   # 2M chars — rejected entirely if exceeded
CHUNK_THRESHOLD  = 500_000     # 500k chars — chunked processing if exceeded
CHUNK_SIZE       = 100_000     # 100k chars per chunk
MAX_OUTPUT_SIZE  = 5000        # hard cap on the final output
DEFAULT_MIN_LENGTH_FOR_SUMMARIZATION = 5000  # skip processing below this value
```

- `< 5000 chars` → skip processing, return the raw content directly
- `5000 ~ 500K chars` → single-pass LLM summary
- `500K ~ 2M chars` → chunked processing + synthesis
- `> 2M chars` → reject processing

### Chunked Processing

`_process_large_content_chunked` (`tools/web_tools.py:538`):

1. Split the content into 100K-char chunks
2. Summarize each chunk in parallel (`asyncio.gather`)
3. Synthesize all chunk summaries into a unified summary
4. Hard limit: final output ≤ 5000 chars

**Design highlights**:
- Each chunk uses a **dedicated prompt** ("this is a section of a large document; do not write an introduction or conclusion")
- All chunks are processed in parallel, not waited on serially
- The synthesis step **removes redundancy** and consolidates into a coherent summary
- If synthesis fails, it **falls back to concatenating all chunk summaries**

## Security Design

| Layer | Protection | Implementation |
|---|---|---|
| **URL secret injection** | Prevents API keys embedded in URLs | Checks for embedded secrets before extraction |
| **SSRF protection** | Blocks access to private addresses | `is_safe_url()` (`tools/url_safety.py`) |
| **Website policy** | Blocks blacklisted domains | `check_website_access()` (`tools/website_policy.py`) |
| **Redirect check** | Blocks redirects to internal addresses | Re-validates the policy by `sourceURL` after the provider extracts |

Policy validation is pushed down into each provider plugin: the Firecrawl plugin re-invokes `check_website_access()` before and after fetching and on every crawled page; on a hit it returns a result item with a `blocked_by_policy` field instead of raising an exception.

### Base64 Image Cleanup

```python
def clean_base64_images(text: str) -> str:
    """Remove base64-encoded images, replacing them with a placeholder"""
    # Prevents large amounts of base64 data from crowding out the context window
```

## Debug Mode

```bash
export WEB_TOOLS_DEBUG=true
```

Once enabled, `DebugSession` (`tools/web_tools.py:317`) records all tool calls, parameters, response sizes, LLM compression metrics, and the final results.

## Configuration and Operations

### Choosing a Backend

```yaml
# config.yaml
web:
  backend: firecrawl         # shared fallback: all capabilities
  search_backend: searxng    # optional: use SearXNG for web_search only
  extract_backend: firecrawl # optional: use Firecrawl for web_extract only
  crawl_backend: tavily      # optional: use Tavily for web_crawl only
  use_gateway: false         # prefer the managed Gateway when Firecrawl is dual-path
```

It is recommended to configure interactively via `hermes tools` (the picker lines are dynamically generated from each plugin's `get_setup_schema()`).

### Environment Variables

```bash
# Firecrawl direct mode
export FIRECRAWL_API_KEY=fc-xxx
export FIRECRAWL_API_URL=https://your-self-hosted.com   # self-hosted, optional
# Tavily / Exa / Parallel
export TAVILY_API_KEY=tav-xxx
export EXA_API_KEY=exa-xxx
export PARALLEL_API_KEY=par-xxx
# SearXNG / Brave (Free)
export SEARXNG_URL=https://your-searxng-instance
export BRAVE_SEARCH_API_KEY=brave-xxx
# LLM processing configuration
export AUXILIARY_WEB_EXTRACT_MODEL=google/gemini-3-flash-preview
```

### Disabling LLM Processing

```python
# Fast extraction, no compression needed
content = await web_extract_tool(["https://example.com"], use_llm_processing=False)
```

## New Search Backends and Split by Capability (v0.13.0+)

`tools/web_tools.py:143,156,215,1198` introduces **SearXNG** as a search-only backend and allows **choosing a backend per capability (search / extract / browse)**:

```yaml
# config.yaml
web:
  search: searxng        # search only goes through SearXNG (open-source, self-hosted metasearch)
  extract: firecrawl     # extraction still goes through Firecrawl
  browse: exa            # browse/crawl goes through Exa
```

### Free Search Backends (v0.14.0+)

`tools/web_tools.py`:

- **Brave Search** (free tier) — a generous free tier
- **DuckDuckGo (DDGS)** — `_ddgs_package_importable()` triggers a lazy install, no API key needed

Added to the lineup alongside Tavily / SearXNG / Exa, to be chosen based on budget and rate-limit needs.

## `x_search` — X / Twitter as a First-Class Citizen (v0.14.0+)

`tools/x_search_tool.py` + `tools/xai_http.py`: the agent searches the X timeline, finds threads, and locates posts directly. Authenticate with either X OAuth or an API key. No need for a skill / custom integration — the native tool delivers directly.

## `video_analyze` — Native Video Understanding (v0.13.0+)

`tools/vision_tools.py:1168,1376,1401-1414` `video_analyze_tool`: available on multimodal models such as Gemini; the agent directly "watches a video" to understand its content.

## `vision_analyze` — Raw Pixels Passed Straight to the Vision Model (v0.14.0+)

`tools/vision_tools.py:633` `async def vision_analyze_tool`: when the model supports vision (GPT-5, Claude, Gemini, Grok-vision), it **sends the raw pixels directly** into the model (`image_data_url` + `type: "image"`), no longer converting to a text description first and round-tripping, avoiding degraded "second-hand vision".

## `video_generate` — Unified and Pluggable (v0.14.0+)

`tools/video_generation_tool.py`: one tool, any video model; register a new video provider through the plugin interface without forking. SDKs such as Pixverse and Camofox are installed by `tools/lazy_deps.py` on first use.

## Relationship to Other Systems

- [[auxiliary-client-architecture]] — LLM content processing calls the summarization model through the auxiliary client
- [[tool-registry-architecture]] — web_search/web_extract/web_crawl are registered through the registry
- [[browser-tool-architecture]] — the docs recommend preferring web_tools for simple information retrieval
- [[context-compressor-architecture]] — a similar LLM-compression philosophy applied to different scenarios
