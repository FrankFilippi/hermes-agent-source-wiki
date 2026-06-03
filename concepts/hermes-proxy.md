---
title: Hermes Proxy (OAuth → OpenAI-Compatible Local Proxy)
created: 2026-05-22
type: concept
tags: [proxy, oauth, openai-compatible, adapter, credential-forwarding]
sources: [hermes_cli/proxy/__init__.py, hermes_cli/proxy/cli.py, hermes_cli/proxy/server.py, hermes_cli/proxy/adapters/base.py, hermes_cli/proxy/adapters/__init__.py, hermes_cli/proxy/adapters/nous_portal.py, hermes_cli/proxy/adapters/xai.py]
---

# Hermes Proxy

## Overview

`hermes proxy` **exposes OAuth subscriptions (Nous Portal, xAI SuperGrok, and in the future Claude Pro / ChatGPT Pro) as an OpenAI-compatible local HTTP endpoint**. Any client that speaks the OpenAI API (Codex CLI, Aider, Cline, Continue, your own scripts) can connect directly, with no API key, reusing the subscriptions you already have.

Landed in v0.14 (PR `#25969`). The code lives in `hermes_cli/proxy/`.

### Design Principles

> The proxy is intentionally minimal. It does NOT mediate, log, transform, or rewrite request/response bodies—it's a credential-attaching forwarder.
> —— `hermes_cli/proxy/server.py:1-10`

Strip the client Authorization header → inject the upstream OAuth bearer → pass SSE/JSON through verbatim. No prompt rewriting, billing interception, or logging whatsoever.

---

## Startup

```bash
hermes proxy start [--provider nous|xai] [--host 127.0.0.1] [--port 8645]
```

| Parameter | Default | Description |
|------|------|------|
| `--provider` | `nous` | upstream adapter name |
| `--host` | `127.0.0.1` | bind address; `0.0.0.0` opens it to the LAN |
| `--port` | `8645` | port |

Entry point: `hermes_cli/proxy/cli.py:30-75` `cmd_proxy_start()`:

1. Check that aiohttp is available (line 35); if missing, suggest `hermes-agent[messaging]`
2. Resolve the adapter by provider name (line 41)
3. Verify already logged in via `adapter.is_authenticated()` (line 46)
4. `asyncio.run(run_server(adapter, host=host, port=port))` (line 69)

Server startup: `server.py:255-300` `run_server()` brings up an aiohttp TCP site + signal handler.

### Status Check

```bash
hermes proxy status
hermes proxy providers   # or proxy list
```

`status` outputs the adapter's readiness + token expiry time.

---

## Adapter Abstraction

### `UpstreamCredential` (`adapters/base.py:21-36`)

```python
@dataclass(frozen=True)
class UpstreamCredential:
    bearer: str                  # the token itself, without the "Bearer " prefix
    base_url: str                # e.g. https://inference-api.nousresearch.com/v1
    token_type: str = "Bearer"
    expires_at: Optional[str] = None
```

### `UpstreamAdapter` ABC (`adapters/base.py:38-107`)

| Method | Purpose |
|------|------|
| `name` (property) | provider key, e.g. `"nous"` |
| `display_name` (property) | log name |
| `allowed_paths` (property) | `FrozenSet[str]` allowlisted paths |
| `is_authenticated()` | quick non-blocking check |
| `get_credential()` | return a fresh bearer + base_url (refreshing if necessary) |
| `get_retry_credential()` | provide an alternate credential after an upstream 401 (optional) |

### Registry (`adapters/__init__.py:16-19`)

```python
ADAPTERS: Dict[str, Type[UpstreamAdapter]] = {
    "nous": NousPortalAdapter,
    "xai": XAIGrokAdapter,
}
```

The `get_adapter(name) → UpstreamAdapter` factory is at line 22.

---

## Supported Providers

### Nous Portal (`nous`)

The `NousPortalAdapter` class is at `adapters/nous_portal.py:50`; the `allowed_paths` property at line 67 returns the module-level `_ALLOWED_PATHS` (line 40-47).

**Allowlist**:
```python
{"/chat/completions", "/completions", "/embeddings", "/models"}
```

**OAuth integration**:

- Reads the `~/.hermes/auth.json` state
- Calls `resolve_nous_runtime_credentials()` to refresh the access token + obtain/exchange the `agent_key`
- Dual mode: auto + legacy session key; on 401, automatically retries with the legacy bearer
- base URL: `DEFAULT_NOUS_INFERENCE_URL` (typically `https://inference-api.nousresearch.com/v1`, line 140)

### xAI Grok OAuth (`xai`)

The `XAIGrokAdapter` class is at `adapters/xai.py:31`; the `allowed_paths` property at line 49 returns the module-level `_ALLOWED_PATHS` (line 20-28).

**Allowlist**:
```python
{"/responses", "/chat/completions", "/completions", "/embeddings", "/models"}
```
Compared to Nous, it has the additional `/responses` endpoint.

**OAuth integration**:

- `CredentialPool` credential pool (`load_pool("xai-oauth")`, line 104)
- `pool.select()` picks an available credential (line 65)
- On 401: refresh first; on failure, mark exhausted and rotate (line 90-92)

**base URL**: the credential entry's `runtime_base_url` or `base_url`, defaulting to `DEFAULT_XAI_OAUTH_BASE_URL` (line 122-127)

**Auth hint**: `"hermes auth add xai-oauth --type oauth"` (line 34)

---

## Route Shape

All requests are mounted at `/v1/<path>`:

```python
app.router.add_route("*", "/v1/{tail:.*}", handle_proxy)
```
Location: `server.py:250`

For example, the nous adapter on `127.0.0.1:8645`:

- `POST /v1/chat/completions`
- `POST /v1/completions`
- `POST /v1/embeddings`
- `GET /v1/models`

Health check (not forwarded):

- `GET /health` → JSON status + upstream name (line 99-106)

**Path validation**: `rel_path not in adapter.allowed_paths` → returns 404 `path_not_allowed` (line 124-131)

---

## Request Forwarding

`handle_proxy()` is at `server.py:119-246`:

1. Extract the relative path
2. Validate the path against the allowlist
3. `adapter.get_credential()` obtains bearer + base_url; on failure → 401 `upstream_auth_failed` (line 134-137)
4. Read the body into memory (line 143)
5. **Filter hop-by-hop headers** (line 153), see below
6. Inject `Authorization: Bearer <cred.bearer>` (line 154)
7. Assemble the upstream URL: `<base_url><rel_path>?<query_string>` (line 148-151)
8. aiohttp sends it: connect timeout 15s, read timeout 300s (line 145)

### Hop-by-hop Header Filtering (`server.py:36-50`)

```python
_HOP_BY_HOP_HEADERS = frozenset({
    "host", "content-length", "connection", "keep-alive",
    "proxy-authenticate", "proxy-authorization", "te", "trailers",
    "transfer-encoding", "upgrade", "authorization",
})
```

Request headers are filtered at line 153; response headers are filtered at line 230 (preserving Content-Encoding / Content-Length, recomputed by aiohttp).

### 401 Retry (`server.py:209-225`)

When the upstream returns 401:

1. `adapter.get_retry_credential(failed_credential=cred, status_code=401)`
2. Nous: when the JWT fails, retry with the legacy session key
3. xAI: pool refresh; on failure, rotate to the next available credential
4. Obtain a new credential → resend the request

---

## Streaming Responses

Forwarded entirely verbatim:

1. Start a `web.StreamResponse`, inheriting the upstream status + filtered headers (line 228-231)
2. `async for chunk in upstream_resp.content.iter_any():` chunked reading (line 235)
3. Write directly back to the client (line 237)
4. SSE frames are preserved byte for byte:

```
data: {"choices":[{"delta":{"content":"Hello"}}]}

data: {"choices":[{"delta":{"content":" world"}}]}

data: [DONE]
```

---

## Error Responses

OpenAI-style JSON (`_json_error()` line 56):

```json
{
  "error": {
    "message": "...",
    "type": "code_string",
    "code": "code_string"
  }
}
```

| code | HTTP | Trigger |
|------|------|------|
| `upstream_auth_failed` | 401 | the adapter cannot obtain a credential |
| `path_not_allowed` | 404 | path not in allowed_paths |
| `upstream_unreachable` | 502 | cannot connect to the upstream |
| `upstream_timeout` | 504 | upstream timed out |

---

## Concurrency Safety

Within the adapter, a thread lock serializes credential resolution:

- `NousPortalAdapter._lock` in `_get_credential()` (line 102)
- `XAIGrokAdapter._lock` in `get_credential()` (line 57)

Cross-process token refresh and persistence are handled by each adapter's own auth subsystem (Nous's shared runtime resolver, xAI's credential pool).

---

## Client Configuration Example

Any OpenAI-compatible client:

```bash
export OPENAI_API_KEY=any-string-ignored
export OPENAI_BASE_URL=http://127.0.0.1:8645/v1
```

Then `aider --model claude-opus-4-7`, `cline`, `codex`, etc. work directly, with the credential injected by the proxy.

---

## File Index

| Function | File : line |
|------|-----------|
| Module docstring + exports | `__init__.py:1-21` |
| CLI `proxy start` | `cli.py:30` |
| CLI `proxy status` | `cli.py:78` |
| `create_app()` aiohttp factory | `server.py:85` |
| `handle_proxy()` | `server.py:119` |
| `_filter_request_headers` / `_filter_response_headers` | `server.py:62` / `:72` |
| `UpstreamCredential` | `adapters/base.py:21` |
| `UpstreamAdapter` ABC | `adapters/base.py:38` |
| Registry + `get_adapter()` | `adapters/__init__.py:16` |
| `NousPortalAdapter` class | `adapters/nous_portal.py:50` |
| `_ALLOWED_PATHS` (Nous) | `adapters/nous_portal.py:40` |
| `XAIGrokAdapter` class | `adapters/xai.py:31` |
| `_ALLOWED_PATHS` (xAI) | `adapters/xai.py:20` |

> Module-level constants: `hermes_cli/goals.py` 762 lines, `kanban_db.py` 6286 lines, `agent/curator.py` 1781 lines, `proxy/server.py` 308 lines, `proxy/adapters/base.py` 109 lines (as of HEAD `09afafb87`).

---

## What It Does NOT Do

- Does not cache
- Does not log request bodies
- Does not modify prompts / tools
- Does not bill
- Does not rate-limit (beyond the upstream itself)
- Does not do token translation

Any of the above needs should be handled at a higher layer, or with a dedicated LLM gateway product (such as LiteLLM). The whole point of Hermes proxy is to **let an OAuth subscription "masquerade" as an API key**, and nothing more.

---

*Last verified: 2026-05-22, HEAD `09afafb87`*
