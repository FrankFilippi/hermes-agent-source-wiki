---
title: Credential Pool and Environment Isolation System
created: 2026-04-07
updated: 2026-05-18
type: concept
tags: [architecture, credentials, security, isolation]
sources: [agent/credential_pool.py, hermes_cli/auth.py]
---

# Credential Pool and Environment Isolation System

## Design Rationale

Enterprise scenarios need multiple API keys to achieve:
1. **Load balancing** — multiple keys share the request load
2. **Failover** — automatically switch when one key is rate-limited
3. **Cost control** — different keys have different budgets

Hermes implements a **credential pool system** that supports automatic rotation across multiple keys.

## Credential Pool Architecture

The core data structures are located in `agent/credential_pool.py` (not `tools/`):

- **`PooledCredential`** — a single credential entry (dataclass), containing `runtime_api_key`, `runtime_base_url`, exhaustion state, and counters
- **`CredentialPool`** — the credential pool, managing the selection, rotation, and recovery of multiple credentials

### 4 Pool Selection Strategies

```yaml
# config.yaml
credential_pool:
  strategy: round_robin  # default
```

| Strategy | Behavior |
|------|------|
| `fill_first` | always use the first one until it is exhausted, then switch to the next |
| `round_robin` | rotate in order, sharing load evenly |
| `random` | randomly pick an available one |
| `least_used` | pick the one used the fewest times |

### Key Methods

- `select()` — select the next available credential according to the strategy
- `mark_exhausted(entry)` — mark as exhausted + auto-rotate (exhaustion TTL is 1 hour, automatically recovers on expiry)
- `try_refresh(entry)` — OAuth token refresh
- `has_available()` — whether any available credentials remain

## Credential Rotation Logic

```python
# 402 (billing exhausted) — rotate immediately
if status_code == 402:
    next_entry = pool.mark_exhausted_and_rotate(status_code=402, ...)
    if next_entry:
        self._swap_credential(next_entry)
        return True, False

# 429 (rate limit) — retry the first time, rotate the second time
if status_code == 429:
    if not has_retried_429:
        return False, True  # retry the same credential
    next_entry = pool.mark_exhausted_and_rotate(status_code=429, ...)
    if next_entry:
        self._swap_credential(next_entry)
        return True, False

# 401 (unauthorized) — refresh first, rotate on failure
if status_code == 401:
    refreshed = pool.try_refresh_current()
    if refreshed:
        self._swap_credential(refreshed)
        return True, has_retried_429
    # refresh failed — rotate
    next_entry = pool.mark_exhausted_and_rotate(status_code=401, ...)
    if next_entry:
        self._swap_credential(next_entry)
        return True, False
```

## Credential Swap

```python
def _swap_credential(self, entry) -> None:
    """Swap the credential"""
    runtime_key = getattr(entry, "runtime_api_key", None)
    runtime_base = getattr(entry, "runtime_base_url", None) or self.base_url
    
    if self.api_mode == "anthropic_messages":
        self._anthropic_client.close()
        self._anthropic_api_key = runtime_key
        self._anthropic_base_url = runtime_base
        self._anthropic_client = build_anthropic_client(runtime_key, runtime_base)
        self._is_anthropic_oauth = _is_oauth_token(runtime_key)
        self.api_key = runtime_key
        self.base_url = runtime_base
        return
    
    # OpenAI-compatible mode
    self.api_key = runtime_key
    self.base_url = runtime_base.rstrip("/")
    self._client_kwargs["api_key"] = self.api_key
    self._client_kwargs["base_url"] = self.base_url
    self._replace_primary_openai_client(reason="credential_rotation")
```

## OAuth Dead-Token Quarantine

MiniMax / Codex / xAI OAuth now quarantine a dead token on a **terminal refresh failure**: when a refresh triggers an `AuthError` requiring re-login (`relogin_required`), the `access_token`, `refresh_token`, and `expires_at` are stripped from `auth.json` and a `last_auth_error` record is written. This way subsequent calls **fail fast** and no longer initiate network retries (`hermes_cli/auth.py:6795-6811`, following the existing Nous quarantine pattern).

## Nous Invoke JWT Priority

Nous inference authentication now prefers a **scope-limited invoke JWT** (`invoke_jwt` in `auth.json`), using it directly as the `access_token` for inference. When JWT authentication is unavailable or fails, it falls back to the legacy opaque 24-hour session key (`hermes_cli/auth.py:16-17,89-94`). Setting `HERMES_AGENT_USE_LEGACY_SESSION_KEYS` forces the legacy path, for debugging or rollback.

## Environment Isolation

```python
# HERMES_HOME isolation
def get_hermes_home() -> Path:
    """Get the Hermes home directory (supports Profile override)"""
    env_override = os.getenv("HERMES_HOME")
    if env_override:
        return Path(env_override)
    return Path.home() / ".hermes"

# Profile support
# ~/.hermes/ is the default Profile
# HERMES_HOME=/path/to/custom uses a custom Profile
```

### What Profile Isolation Covers

| Content | Isolated | Shared |
|------|------|------|
| Configuration (config.yaml) | ✅ | ❌ |
| Keys (.env) | ✅ | ❌ |
| Skills (~/.hermes/skills/) | ✅ | ❌ |
| Memory (~/.hermes/memories/) | ✅ | ❌ |
| Session database | ✅ | ❌ |
| Code repository | ❌ | ✅ |

## Terminal Backend Environment Isolation

```python
# tools/environments/
# Each terminal backend provides an isolated execution environment

local.py      # local execution (shared filesystem)
docker.py     # Docker container isolation
ssh.py        # SSH remote execution
modal.py      # Modal serverless isolation
daytona.py    # Daytona sandbox isolation
singularity.py # Singularity container isolation
```

## Advantage Analysis

### Comparison with Other Agent Frameworks

| Feature | Hermes | Cursor | OpenCode |
|------|--------|--------|----------|
| Credential pool | ✅ multi-key rotation | ❌ | ❌ |
| Automatic failover | ✅ 402/429/401 | ❌ | ❌ |
| OAuth refresh | ✅ automatic | ❌ | ❌ |
| Profile isolation | ✅ HERMES_HOME | ❌ | ❌ |
| Terminal backend isolation | ✅ 6 backends | ❌ | ✅ Docker |

## Related Pages

- [[interrupt-and-fault-tolerance]] — interrupt propagation and fault tolerance (credential rotation logic)
- [[auxiliary-client-architecture]] — the auxiliary client uses the credential pool to obtain authentication
- [[configuration-and-profiles]] — Profile isolation and credential management

## Related Files

- `agent/credential_pool.py` — credential pool (4 strategies + exhaustion recovery)
- `hermes_cli/auth.py` — credential parsing, OAuth dead-token quarantine, Nous invoke JWT
- `tools/environments/` — terminal backend environments
