---
title: Dashboard OAuth Auth Gate (v0.14 increment)
created: 2026-05-27
updated: 2026-06-02
type: concept
tags: [architecture, security, dashboard-auth, oauth, plugins, extensibility, refresh-token]
sources:
  - hermes_cli/dashboard_auth/base.py
  - hermes_cli/dashboard_auth/registry.py
  - hermes_cli/dashboard_auth/middleware.py
  - hermes_cli/dashboard_auth/routes.py
  - hermes_cli/dashboard_auth/cookies.py
  - hermes_cli/dashboard_auth/ws_tickets.py
  - hermes_cli/dashboard_auth/prefix.py
  - hermes_cli/dashboard_auth/audit.py
  - plugins/dashboard_auth/nous/__init__.py
  - hermes_cli/plugins.py
---

# Dashboard OAuth Auth Gate (v0.14 increment)

> **NEW 2026-05-27**: the dashboard has been extended from supporting only loopback `_SESSION_TOKEN` single-auth into a pluggable OAuth provider gate. Phases 0–7 were merged into master on the same day (19 `feat(dashboard-auth*)` + several fix/test, commits `8773bbf` → `2fc4615`).

## Positioning and Trigger Conditions

The Dashboard web server (`hermes dashboard`) originally relied on a loopback-injected `_SESSION_TOKEN` for same-origin access validation, usable only with `--insecure` or when bound to loopback. This upgrade makes it a pluggable OAuth gate:

```text
should_require_auth(host, insecure) →
    auth_required: bool  (stash on app.state)
```

- **loopback + no --insecure** → `auth_required = False` (keeps the old `_SESSION_TOKEN` path)
- **non-loopback + no --insecure** → `auth_required = True`, loads `AuthGateMiddleware`
- **--insecure** → always False (ops escape hatch)

`hermes_cli/dashboard_auth/__init__.py`, `hermes_cli/dashboard_auth/middleware.py:32`; the decision is in the two phase-0 commits `8773bbf` + `949ad95`.

## Module Structure

`hermes_cli/dashboard_auth/` (10 files, 1868 lines):

| File | Lines | Responsibility |
|------|------|------|
| `base.py` | 158 | `DashboardAuthProvider` ABC + 3 exception classes + 2 dataclasses + `assert_protocol_compliance` |
| `registry.py` | 58 | Process-level thread-safe dict + `register_provider` / `list_providers` / `get_provider` |
| `middleware.py` | 207 | FastAPI middleware — whitelist + cookie validation + dual HTML/JSON 401 |
| `routes.py` | 456 | `/auth/login` / `/auth/callback` / `/auth/logout` / `POST /api/auth/ws-ticket` |
| `cookies.py` | 234 | `session_at` / `session_rt` / PKCE cookie helpers |
| `login_page.py` | 384 | `/login` HTML (Nous DS style) |
| `ws_tickets.py` | 87 | Single-use 30s TTL WS-upgrade ticket |
| `prefix.py` | 157 | `X-Forwarded-Prefix` reverse-proxy mount |
| `audit.py` | 87 | json-lines audit log |
| `__init__.py` | 40 | Public API |

Nous official provider: `plugins/dashboard_auth/nous/__init__.py` (582 lines) + `plugin.yaml`.

## Provider Protocol (ABC)

`base.py:65-122` defines a 5-method lifecycle:

```python
class DashboardAuthProvider(ABC):
    name: str = ""           # stable lowercase identifier, never mutable
    display_name: str = ""   # user-visible label on the /login panel

    @abstractmethod
    def start_login(self, *, redirect_uri: str) -> LoginStart:
        """1) user clicks 'Log in with X', returns the OAuth redirect URL + PKCE/CSRF cookie"""

    @abstractmethod
    def complete_login(self, *, code, state, code_verifier, redirect_uri) -> Session:
        """3) /auth/callback: exchange code + verifier for a Session"""

    @abstractmethod
    def verify_session(self, *, access_token: str) -> Optional[Session]:
        """4) validate per request; None = expired/invalid, triggers refresh or re-login"""

    @abstractmethod
    def refresh_session(self, *, refresh_token: str) -> Session:
        """5) rotate when about to expire"""

    @abstractmethod
    def revoke_session(self, *, refresh_token: str) -> None:
        """6) /auth/logout; best-effort is fine"""
```

Exception → HTTP status code mapping (enforced at the middleware layer):

| Exception | HTTP | Trigger |
|------|------|------|
| `ProviderError` | 503 | IDP unreachable / network failure |
| `InvalidCodeError` | 400 | callback `code` / `state` validation failed |
| `RefreshExpiredError` | 302 → `/login` | refresh token is dead, clear cookie and force re-login |

### Session dataclass

```python
@dataclass(frozen=True)
class Session:
    user_id: str
    email: str
    display_name: str
    org_id: str          # set to empty string for providers with no org concept
    provider: str        # matches the registry's name
    expires_at: int      # the access_token's exp claim
    access_token: str    # opaque to the provider, Hermes does not parse it
    refresh_token: str
```

### LoginStart dataclass

```python
@dataclass(frozen=True)
class LoginStart:
    redirect_url: str           # the browser navigates here
    cookie_payload: dict[str, str]  # PKCE state / CSRF nonce
```

The cookies in `cookie_payload` must be HttpOnly + Secure (when HTTPS) + SameSite=Lax + TTL ≤ 10 minutes.

### Protocol Compliance Check

`assert_protocol_compliance(cls)` (`base.py:125-158`): a plugin's unit test must call it:

```python
def test_protocol_compliance():
    assert_protocol_compliance(MyProvider)
```

It checks that the 5 abstract methods are implemented, the 2 attributes are non-empty, and `__abstractmethods__` is cleared. On failure it raises `TypeError`, and a broken plugin does not go live.

## Registry — Process-Level Singleton

`registry.py:23-44`:

```python
_lock = threading.Lock()
_providers: dict[str, DashboardAuthProvider] = {}

def register_provider(provider: DashboardAuthProvider) -> None:
    assert_protocol_compliance(type(provider))
    with _lock:
        if provider.name in _providers:
            raise ValueError(f"dashboard-auth provider already registered: {provider.name!r}")
        _providers[provider.name] = provider
```

- **fail-fast at register time**: a protocol error raises `TypeError`, a duplicate name raises `ValueError`
- **The PluginContext layer does try/except and downgrades to a warning** (`hermes_cli/plugins.py:582-590`) — a broken plugin does not crash the host
- **list_providers / get_provider** are the data source for the middleware and the `/api/auth/providers` endpoint

## Middleware Gate

`middleware.py:32-46` public route whitelist (prefix matching, order matters):

```python
_GATE_PUBLIC_PREFIXES: tuple[str, ...] = (
    "/auth/login",
    "/auth/callback",
    "/auth/logout",
    "/login",
    "/api/auth/providers",
    "/assets/",
    "/favicon.ico",
    "/ds-assets/",
    "/fonts/",
    "/fonts-terminal/",
)
```

Pass decision:
1. Public path → pass directly
2. Otherwise read cookie → `provider.verify_session()` → if ok then `request.state.session = Session(...)` and continue
3. Failure + HTML request → 302 → `/login?next=<original path>`
4. Failure + `/api/*` request → 401 JSON envelope `{"error": "auth_required", "next": "..."}`

When `auth_required = False`, the entire middleware is a no-op, falling back to the legacy `_SESSION_TOKEN` `auth_middleware`.

## Cookie System

`cookies.py` (234 lines):
- `session_at`: access token (short TTL)
- `session_rt`: refresh token (long TTL)
- `pkce_*`: PKCE verifier / state / nonce (≤10 minutes TTL)

**`__Host-` / `__Secure-` prefixes** (`b26d81d`):
- `__Host-session_at` — forces Secure + Path=/ + no Domain
- `__Secure-session_at` — forces Secure (may have Domain)
- the browser rejects cross-subdomain injection based on the prefix, mitigating cookie-injection risk in reverse-proxy + multi-tenant scenarios

## WebSocket Single-Use Ticket

A browser-native WebSocket upgrade cannot carry an `Authorization` header. `ws_tickets.py` provides a separate "post-auth short-lived credential" path:

```python
TTL_SECONDS = 30

def mint_ticket(*, user_id: str, provider: str) -> str:
    """Generate a 32-byte URL-safe random ticket, single-use, 30s TTL"""

def consume_ticket(ticket: str) -> Dict[str, Any]:
    """Validate and pop; expired/unknown/already-used all raise TicketInvalid"""
```

- SPA flow: `fetch POST /api/auth/ws-ticket` (cookie-authenticated) → get `ticket` → `wss://...?ticket=<token>` upgrade
- error logs print only the first 8 chars + `…`, the secret never appears in full
- all 4 WS endpoints go through `_ws_auth_ok(request)` validation

## Nous Portal Provider — Always On + per-instance client_id

`plugins/dashboard_auth/nous/__init__.py` (582 lines) implements `nous-account-service/docs/agent-dashboard-oauth-contract.md` (PR #180).

### Configuration Surface

env > config.yaml (an empty value counts as unset):

```yaml
# config.yaml — canonical
dashboard:
  oauth:
    client_id: agent:{agent_instance_id}   # required
    portal_url: https://portal.example     # optional

# env — for Fly.io platform secret injection, avoiding baking it into config.yaml
HERMES_DASHBOARD_OAUTH_CLIENT_ID   # same shape
HERMES_DASHBOARD_PORTAL_URL        # default https://portal.nousresearch.com
HERMES_DASHBOARD_PUBLIC_URL        # base-URL override for assembling the OAuth redirect_uri (public deployment)
```

### Protocol Highlights

- **client_id per-instance**: `agent:{instance_id}` shape; the token's `agent_instance_id` claim is cross-checked against the suffix — defense-in-depth
- **scope**: only `agent_dashboard:access` (without OIDC `openid` / `profile` / `email`)
- **JWT validation**: RS256 + `/.well-known/jwks.json` + 5-minute JWKS cache
- **V1 has no refresh token**: `refresh_session` always raises `RefreshExpiredError` → middleware jumps to `/auth/login` (contract limitation, to be added in V2)

### Always-on Behavior

`b3dc539` "Nous plugin always-on; default portal URL; specific error messages":
- the bundled `kind: backend` plugin auto-loads
- but `register_provider()` only when `client_id` is actually configured — so loopback / `--insecure` operators bear no burden
- on validation failure, the token's `iss` / `aud` are passed through into the error message for easier diagnosis (`a498485`)

## Plugin Hook Integration

`hermes_cli/plugins.py:558-594`:

```python
def register_dashboard_auth_provider(self, provider) -> None:
    """Register a dashboard auth provider."""
    from hermes_cli.dashboard_auth import (
        DashboardAuthProvider, register_provider,
    )
    if not isinstance(provider, DashboardAuthProvider):
        logger.warning(
            "Plugin %r tried to register a dashboard-auth provider "
            "that does not inherit from DashboardAuthProvider. Ignoring.",
            self.manifest.name,
        )
        return
    try:
        register_provider(provider)
    except (TypeError, ValueError) as e:
        logger.warning(...)
        return
    logger.info(...)
```

Error handling is uniform: exceptions are swallowed into warnings, and a broken plugin does not crash the host.

## fail-closed and hardening

- **Refuse to start when no provider is registered**: in gated mode, if `list_providers()` is empty, the dashboard fails closed directly (`53736b3`) — preventing a misconfiguration from running wide open
- **proxy_headers enabled only when gated**: `X-Forwarded-For` / `X-Forwarded-Proto` are trusted only when the gate is enabled, otherwise there is an IP-spoofing risk
- **`_SESSION_TOKEN` not injected into the SPA bundle**: in gated mode the SPA bundle must rely on cookie/ticket, avoiding misuse of the old token path
- **discover before serve**: `cmd_dashboard` triggers plugin discovery before `start_server` (`4272977`) — otherwise the Nous provider would register too late → fail-closed false trigger
- **`bypass loopback WS peer check` in gated mode** (`c310419`) — in gated mode WS auth is provided by the ticket, so the original loopback check no longer applies
- **`next=` pass-through**: the login page + PKCE cookie carry `next=<original path>` together, and after login completes the redirect goes back (`034ad95`)
- **stub token fixed-length sig suffix** (`866cc98`) — prevents a timing oracle from distinguishing length

## Phase Evolution Timeline (commits landing the same day)

| Phase | Description | Key commit |
|-------|------|-------------|
| 0 | `should_require_auth` + `app.state.auth_required` | `8773bbf` + `949ad95` + `f2b479e` |
| 1 | ABC + Session/LoginStart + 3 exceptions | `2dc6d03` |
| 2 | Registry + tests | `1bbfed7` |
| 3a | Cookie helpers + audit log | `a30c4d8` + `865cae4` |
| 3b | Gate middleware + `/auth/*` routes + `/login` HTML | `5b17eab` |
| 3c | fail-closed + proxy_headers + suppress _SESSION_TOKEN | `53736b3` |
| 4 | Plugin Hook `register_dashboard_auth_provider` | `c32b17f` |
| 4b | Nous OAuth Provider plugin | `848baeb` |
| 5a | WS ticket single-use + `/api/auth/ws-ticket` | `b69fce9` |
| 5b | `_ws_auth_ok` + 4 endpoints integrated | `b2360ba` |
| 5c | SPA `getWsTicket()` + `buildWsAuthParam()` | `8971e94` |
| 6 | 401 re-auth envelope + `next=` pass-through | `5e9308b` |
| 7 | SPA `AuthWidget` + `/api/status` auth fields | `2fc4615` |
| 7b | `/login` redesigned to Nous DS | `0af37ff` |
| ext | `HERMES_DASHBOARD_PUBLIC_URL` / `dashboard.public_url` | `a890389` |
| ext | canonical `dashboard.oauth` config | `61dcc33` |
| ext | `X-Forwarded-Prefix` + `__Host-` / `__Secure-` cookie | `b26d81d` |
| ext | Nous always-on + default portal URL + error refinement | `b3dc539` |
| ext | token `iss`/`aud` passed through to error | `a498485` |
| ext | `cmd_dashboard` triggers plugin discovery | `4272977` |
| docs | Phase 7 OAuth Authentication section + web-dashboard.md | `7c9cdbc` |

## Relationship to loopback `_SESSION_TOKEN`

| Mode | auth_required | Auth mechanism | Applies to |
|------|---|-------|------|
| loopback (default) | False | `_SESSION_TOKEN` query/header (same-origin) | localhost development |
| --insecure | False | none (wide open, debugging only) | local/in-container debugging |
| non-loopback + no --insecure | True | OAuth provider + cookie + WS ticket | production deployment / Fly.io / behind reverse proxy |

The old `_SESSION_TOKEN` path has not been removed — it is enabled only when `auth_required=False`; in gated mode it is explicitly suppressed and not injected into the SPA bundle.

## Test Matrix

`tests/plugins/dashboard_auth/` and `tests/test_dashboard_*` cover:
- `cover registry register/get/list/clear semantics` (`1bbfed7`)
- `pin current loopback auth behavior as regression harness` (`f2b479e`)
- `stub auth provider for E2E gate testing` (`628a52f`)
- `strip HERMES_DASHBOARD_OAUTH_* env vars in hermetic fixture` (`c598076`) — prevents host environment from polluting tests

## 2026-06-01 Increment — Dashboard Full Admin Panel Reuses the Existing Gate (#36704, `b571ec298`)

`hermes_cli/web_server.py +786` (6300→7079 lines) adds 17 admin endpoints, all going through the OAuth gate via the existing middleware — **no new exposure surface**:

| Module | Endpoint | Line |
|------|------|------|
| MCP | `GET/POST /api/mcp/servers` + `DELETE/POST /api/mcp/servers/{name}` + `.../test` | 4041 / 4053 / 4089 / 4098 |
| Pairing | `GET /api/pairing` + `approve` / `revoke` / `clear-pending` | 4147 / 4156 / 4178 / 4192 |
| Webhooks | `GET/POST /api/webhooks` + `DELETE /api/webhooks/{name}` | 4237 / 4253 / 4305 |
| Gateway | `POST /api/gateway/{start,stop,restart}` | 4328 / 4338 / 860 |
| Credentials | `GET/POST /api/credentials/pool` + `DELETE .../{provider}/{index}` | 4385 / 4412 / 4446 |
| Memory | `GET /api/memory` + `PUT /api/memory/provider` + `POST /api/memory/reset` | 4484 / 4519 / 4543 |
| Ops | `doctor` / `security-audit` / `backup` / `import` / `hooks` / `checkpoints` / `checkpoints/prune` | 4580 / 4590 / 4605 / 4622 / 4637 / 4673 / 4705 |

The frontend adds 4 new pages `web/src/pages/{McpPage,PairingPage,WebhooksPage,SystemPage}.tsx` (446 + 276 + 447 + 663 lines) + `web/src/App.tsx:78-81 import` + `:131-134` routing + `web/src/lib/api.ts +257` fetch wrappers. 228 lines of tests `tests/hermes_cli/test_dashboard_admin_endpoints.py`.

### Dashboard OAuth `/api/*` Not in the next= Round Trip (`e1eba6f8c`, #36244)

`fix(dashboard-auth): drop /api/* paths from OAuth next= round trip` — previously the redirect back after OAuth completion via the `next=` parameter would include `/api/...` paths (which have no meaningful UI redirect). After the fix, `/api/*` paths are excluded from next=.

See [[2026-06-01-update#2-dashboard-全管理面板]] for details.

---

## 2026-06-02 Increment — Refresh-token Cookie Rotation (#37247, `c10ccaaf`)

`feat(dashboard-auth): rotate dashboard sessions via refresh token (#37247)` — 4 files +428 / -55. Fixes the hard-401 misjudgment where **the browser evicts the access-token cookie after `Max-Age`** (while the refresh token cookie is still present): previously the middleware treated this as "unauthenticated" and forced a full re-login; now it can silently renew the AT using the RT.

### Origin (commit body, empirical)

In the old path, `_attempt_refresh` was triggered **only when the AT existed but was invalid** (i.e. when token-introspection failed). But in the browser scenario the AT simply **disappears** after Max-Age, so no token even reaches introspection — the gate sees no cookie and forcibly clears the RT and jumps to OAuth re-login. The **manual Refresh button path** and the old regression tests both happened to keep the AT present, so this failure mode escaped review.

### Provider Side (`plugins/dashboard_auth/nous/__init__.py`)

| Line | Change |
|---|---|
| `:244-302` | New method `refresh_session(refresh_token)` — POST `grant_type=refresh_token` to the Portal `/token` |
| `:263-266` | Empty RT **fast-fails** without a network call, `RefreshExpiredError` |
| `:269-291` | RT sent both in the body (required by the Portal schema) **and** in the `x-nous-refresh-token` header (log redaction) |
| `:298-302` | `400` → `RefreshExpiredError` (expiry/revocation/replay detection); network error → `ProviderError` |
| `:304-326` | Shared `_token_response_to_session()` handler — **parameterized exception type** (auth-code uses `InvalidCodeError`, refresh uses `RefreshExpiredError`) |
| `:207-242` | `complete_login()` changed to capture the RT the Portal returns on first response (**forward compatibility**: stored as an empty string when missing) |

### Middleware Side (`hermes_cli/dashboard_auth/middleware.py`)

| Line | Change |
|---|---|
| `:236` | `refreshed = _attempt_refresh(request, refresh_token=_rt)` — **AT absent + RT present** also takes the refresh path |
| `:255` | On success, `refresh_token=new_session.refresh_token` is written back into the new cookie (**rotation**, old RT invalidated) |
| `:302` | New function signature `def _attempt_refresh(request, *, refresh_token)` (keyword-only argument, avoiding positional mistakes) |

**Key decisions** (invariants):
- Only hard-bounce (401, letting the frontend jump to OAuth) when **both AT and RT are absent**
- An RT present on its own → take refresh, **skipping AT verification** (no AT to verify)
- A dead/expired RT → `RefreshExpiredError` → fall through to clear-and-relogin

### `_token_response_to_session` Handler Consistent with OAuth (`:304-326`)

```python
# Shape (parameterized exception type)
def _token_response_to_session(response, expired_error_cls):
    if response.status_code == 400:
        raise expired_error_cls(...)  # InvalidCodeError or RefreshExpiredError
    if not response.is_success:
        raise ProviderError(...)
    return Session(
        access_token=..., refresh_token=...,  # both may be empty
        ...
    )
```

— lets `complete_login()` (auth_code → InvalidCodeError) and `refresh_session()` (RT → RefreshExpiredError) go through the same block, **saving 50+ lines of duplication**.

### Cookie System (`hermes_cli/dashboard_auth/cookies.py`)

Compatibility hooks (empirical):
- `:43` comment — `set_session_cookies` accepts `refresh_token=""` (contract-v1 shape, provider returns no RT)
- `:119,129-131` function signature + behavior — an empty RT means "the provider sends no RT, do not set the RT cookie"
- `:148-151` if `refresh_token`: → `cookies.set("refresh_token", refresh_token, ...)` — an empty string takes the else branch and does not set

### Test Matrix

- `tests/hermes_cli/test_dashboard_auth_401_reauth.py` **+89** — **3 key regressions**:
  - `AT_evicted + RT_present` → transparent refresh + write new cookie (200, no 401)
  - `no_cookies` → still 401, jump to re-login
  - `RT_only + dead_RT` → **clean 401**, no 500 (early fail)
- `tests/plugins/dashboard_auth/test_nous_provider.py` **+113** — RT path unit tests + token-response shape tests

### Scope of Impact

- **Does not touch the OAuth flow**: the initial auth_code → token exchange path is completely unchanged; the new hook triggers only when the RT already exists
- **Does not touch the cookie schema**: the RT cookie has existed for a while, this change just finally teaches the middleware to **use** it
- **Does not touch the Provider ABC**: `refresh_session` is an abstract method already declared at `base.py:119` (see §4), which the Nous Provider finally fills in with a concrete implementation

See [[2026-06-02-update#4-dashboard-auth-refresh-token-轮转]] for details.

---

## Related Pages

- [[security-defense-system]] — the overall multi-layer defense framework; dashboard OAuth is a layer newly added in v0.14-late
- [[hook-system-architecture]] — the full table of PluginContext's 8 register_* hooks, of which `register_dashboard_auth_provider:558` is one
- [[provider-plugin-system]] — the same ABC + Registry + Plugin discovery pattern
- [[cli-architecture]] — the `hermes dashboard` subcommand is the gate's entry point
- [[2026-05-27-update]] — landing changelog
- [[2026-06-01-update]] — Dashboard full admin panel (17 new endpoints reusing the gate)
- [[2026-06-02-update]] — Channels page + Admin Panel v2 + Refresh-token rotation
