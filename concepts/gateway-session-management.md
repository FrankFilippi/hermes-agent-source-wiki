---
title: Gateway Session Management Architecture
created: 2026-04-08
updated: 2026-05-20
type: concept
tags: [architecture, module, component, gateway, session-store, multi-platform, auto-resume]
sources: [gateway/session.py, gateway/run.py, gateway/config.py, gateway/platforms/api_server.py]
---

# Gateway Session — Session Management Architecture

## Overview

Gateway Session manages the gateway's **session lifecycle**: session context tracking, message persistence, reset-policy evaluation, and dynamic system-prompt injection.

Core idea: **every platform/user/thread combination has its own independent session, and the session knows where it came from and where it's going.**

## New Capabilities in v0.13.0+

### 1. Automatic Renewal on Gateway Restart (v0.13.0)

Source: `gateway/run.py:3497-3565`.

```
gateway interrupted (crash / hermes update / source-file reload / process killed)
            │
            ▼
startup-phase scan on restart
            │
            ▼
find the session that "was running mid-way when the process was terminated" → mark resume_pending
            │
            ▼
when the next user message arrives
            │
            ▼
auto-resume: continue on the existing conversation rather than creating a new session
```

Key reference (direct quote from a comment):

> "Sessions auto-resume when the gateway comes back."

When the adapter is not yet ready (line 3543), it logs "Skipping auto-resume for %s: adapter not ready" and then waits for the next time.

### 2. `X-Hermes-Session-Key` HTTP Header (v0.13.0)

Source: `gateway/platforms/api_server.py:780-820`.

```http
POST /v1/chat/completions
X-Hermes-Session-Id:  session-abc        # existing: opt-in session continuity
X-Hermes-Session-Key: <opaque-string>    # new: opt-in long-term-memory scope
```

- Additionally accepts the `X-Hermes-Session-Key` header on OpenAI-style APIs.
- Passes it through to the memory provider as a **stable session identifier**.
- **Mandatory authentication**: accepted only on an api_server that has API-key auth configured; otherwise rejected at line 802.

Effect: remote API users can also use Hermes's long-term-memory scope — requests sharing the same key across sessions land in the same memory bucket.

### 3. state.db as the Single Source of Truth + JSONL Retirement (see [[session-search-and-sessiondb]])

A set of post-v0.14.0 refactors removed the dual-storage path; the gateway now **writes only to SQLite state.db**. See the changelog for the detailed commit list.

## Architecture Principles

### Core Data Model

```text
SessionSource (message origin)
    ↓
SessionContext (full session context)
    ↓
SessionEntry (session storage entry)
    ↓
SessionStore (session storage manager)
```

### SessionSource — Message Origin Descriptor

```python
@dataclass
class SessionSource:
    platform: Platform           # telegram, discord, slack, whatsapp...
    chat_id: str                 # chat ID
    chat_name: Optional[str]     # chat name
    chat_type: str               # "dm", "group", "channel", "thread"
    user_id: Optional[str]       # user ID
    user_name: Optional[str]     # user name
    thread_id: Optional[str]     # thread/topic ID
    chat_topic: Optional[str]    # channel topic
    user_id_alt: Optional[str]   # alternate ID such as a Signal UUID
    chat_id_alt: Optional[str]   # Signal group-internal ID
    is_bot: bool                 # whether the message author is a bot/webhook (Discord)
    guild_id: Optional[str]      # Discord guild / Slack workspace / Matrix server scope
```

**Multi-platform adaptation**: different platforms use different ID formats (Telegram uses numeric IDs, Signal uses UUID + group-internal ID); SessionSource provides a unified abstraction.

### SessionKey Construction Rules

```python
def build_session_key(source, group_sessions_per_user=True, thread_sessions_per_user=False):
    """
    DM session:
    → agent:main:{platform}:dm:{chat_id}
    → agent:main:{platform}:dm:{chat_id}:{thread_id}  (with thread)
    
    Group session:
    → agent:main:{platform}:group:{chat_id}:{user_id}  (isolated per user)
    → agent:main:{platform}:group:{chat_id}            (shared session)
    
    Thread session:
    → agent:main:{platform}:thread:{chat_id}:{thread_id}  (shared by default)
    → agent:main:{platform}:thread:{chat_id}:{thread_id}:{user_id}  (per-user)
    """
```

**Design considerations**:
- DM session: isolated per chat, ensuring private conversations stay independent
- Group session: isolated per user by default (each user has their own conversation)
- Thread session: shared by default (all participants see the same conversation); per-user isolation can be enabled via `thread_sessions_per_user`

### PII Redaction

```python
_PHONE_RE = re.compile(r"^\+?\d[\d\-\s]{6,}$")

def _hash_id(value: str) -> str:
    """deterministic 12-character hexadecimal hash"""
    return hashlib.sha256(value.encode()).hexdigest()[:12]

def _hash_sender_id(value: str) -> str:
    return f"user_{_hash_id(value)}"

def _hash_chat_id(value: str) -> str:
    """preserve the platform prefix: telegram:12345 → telegram:<hash>"""
    colon = value.find(":")
    if colon > 0:
        return f"{value[:colon]}:{_hash_id(value[colon+1:])}"
    return _hash_id(value)
```

**Discord exception**: Discord uses the `<@user_id>` mention system, and the LLM needs the real ID to @-mention users, so Discord is not in `_PII_SAFE_PLATFORMS`.

### SessionContext — Dynamic System-Prompt Injection

```python
def build_session_context_prompt(context, redact_pii=False):
    """
    Generates context information injected into the system prompt:
    
    ## Current Session Context
    **Source:** Telegram (DM with lnisang La)
    **User:** lnisang La
    **Connected Platforms:** local, telegram: Connected ✓
    
    **Delivery options for scheduled tasks:**
    - "origin" → Back to this chat (lnisang La)
    - "local" → Save to local files only
    - "telegram" → Home channel (...)
    """
```

**Platform-specific behavior hints**:

```python
if platform == SLACK:
    "You do NOT have access to Slack-specific APIs..."
elif platform == DISCORD:
    "You do NOT have access to Discord-specific APIs..."
```

Prevents the agent from promising to perform operations it cannot complete.

### SessionStore — Session Storage Manager

```python
class SessionStore:
    def __init__(self, sessions_dir, config):
        # prefer SQLite (SessionDB)
        # fall back to JSONL files
        self._db = SessionDB()  # if available
```

**Dual-storage strategy**:
1. **SQLite** (preferred): via `hermes_state.SessionDB`, supports FTS5 full-text search
2. **JSONL** (fallback): simple JSON file storage

### Session Reset Policy

```python
def _is_session_expired(self, entry):
    """
    Check whether the session has expired:
    1. Check whether there is an active background process (if so, not expired)
    2. Get the reset policy for the platform/chat type
    3. Check the idle timeout or the daily reset
    """
```

**Background expiry monitoring**:

```python
# when the session expires:
entry.was_auto_reset = True
entry.auto_reset_reason = "idle"  # or "daily"
entry.reset_had_activity = bool(entry.total_tokens > 0)
```

When the next message arrives, the gateway injects a notice:

```
"⚠️ Previous session expired (idle for 24h). Starting fresh conversation."
```

### Token Tracking

```python
@dataclass
class SessionEntry:
    input_tokens: int = 0
    output_tokens: int = 0
    cache_read_tokens: int = 0
    cache_write_tokens: int = 0
    total_tokens: int = 0
    estimated_cost_usd: float = 0.0
    cost_status: str = "unknown"
    last_prompt_tokens: int = 0  # used for compression pre-check
    memory_flushed: bool = False  # memory-flush marker (persisted)
```

### Atomic Save

```python
def _save(self):
    """write sessions.json atomically using tempfile + os.replace"""
    fd, tmp_path = tempfile.mkstemp(dir=sessions_dir, suffix=".tmp")
    with os.fdopen(fd, "w") as f:
        json.dump(data, f, indent=2)
        f.flush()
        os.fsync(f.fileno())
    os.replace(tmp_path, sessions_file)  # atomic replace
```

**Why atomic writes**: prevent writing an incomplete sessions.json when the gateway crashes.

## Design Superiority

### Flexibility of Session Isolation

| Scenario | Default behavior | Configurable |
|---|---|---|
| DM | isolated per chat | not changeable |
| Group | isolated per user | group_sessions_per_user=False → shared |
| Thread | shared | thread_sessions_per_user=True → isolated per user |

### Comparison with Simple Session Management

| Dimension | Simple approach | Gateway Session |
|---|---|---|
| Multi-platform | needs manual handling | unified SessionSource abstraction |
| Session isolation | fixed policy | configurable (per-user / shared) |
| PII protection | none | automatic hash redaction |
| Context injection | none | dynamic system prompt |
| Reset policy | none | idle/daily auto-reset |
| Cost tracking | none | token usage + cost estimate |
| Persistence | in-memory | SQLite + JSON dual storage |

## Configuration and Operations

### Session Reset Policy

```yaml
# config.yaml
gateway:
  reset_policy:
    dm: idle:24h        # reset DM after 24 hours of inactivity
    group: daily        # reset group daily
    thread: idle:12h    # reset thread after 12 hours of inactivity
```

### Session Isolation

```yaml
gateway:
  group_sessions_per_user: true    # independent session per user in a group
  thread_sessions_per_user: false  # shared session in threads (default)
```

### Viewing Active Sessions

```python
# via the gateway internal API
store._entries  # Dict[session_key, SessionEntry]
```

## API Server — X-Hermes-Session-Key (v2026.5+)

`gateway/platforms/api_server.py` provides OpenAI-compatible endpoints (`/v1/chat/completions`, `/v1/responses`, `/v1/runs`). The OpenAI protocol is **stateless by default** — multiple requests on the same channel are unrelated to one another, and long-term-memory providers (Honcho, Hindsight) cannot attribute them to the same user.

To address this, the **`X-Hermes-Session-Key`** header was introduced, providing a **stable per-channel identifier** that scopes long-term memory, independent of the transcript-scoped `X-Hermes-Session-Id`:

```text
            X-Hermes-Session-Id      X-Hermes-Session-Key
            (transcript)             (channel)
            ┌───────────────┐        ┌───────────────┐
/new ──>    │  rotates      │        │   stable      │
            │  per /new     │        │   per channel │
            │  per agent    │        │   per user    │
            └───────────────┘        └───────────────┘
              ↓                        ↓
       run_agent / SessionDB      Honcho.resolve_session_name
                                  Hindsight document_id
```

It matches the native gateway's `session_key` / `session_id` split semantics: **one stable key per channel, with multiple transcripts rotating on `/new`**.

### `_parse_session_key_header` (line 714)

| Validation | Limit |
|------|------|
| Requires API-key to be enabled | otherwise `X-Hermes-Session-Key` is rejected |
| Sanitize control characters | reject non-printable characters |
| Length cap | 256 chars |

### Endpoints That Honor It

`/v1/chat/completions`, `/v1/responses`, and `/v1/runs` — all three `_create_agent` / `_run_agent` accept the `gateway_session_key` parameter and pass it to `AIAgent(gateway_session_key=...)`; the JSON / SSE responses echo the header; `/v1/capabilities` advertises `session_key_header: "X-Hermes-Session-Key"` so clients can feature-detect.

## Handling a New Message While the Agent Is Running (gateway/run.py line 1920+)

The logic for handling a new user message while the agent of the same session is executing:

```text
new message received on the same session
    │
    ├── /stop         → hard interrupt: interrupt + forcibly clear the _running_agents lock, immediately unlock the session
    ├── /reset /new   → interrupt + clear the pending queue (prevents replay of stale text #2170) → perform reset
    ├── /queue <text> → enqueue: don't interrupt, use it as input for the next turn after the current turn finishes
    ├── /status       → don't interrupt, return the current status directly
    ├── /model        → reject: "Agent is running — wait or /stop first"
    ├── /approve /deny→ bypass the interrupt, route directly to the approval handler (the agent is blocked on an approval event)
    ├── photo         → enqueue without interrupting; multiple photos are auto-merged into the same pending event
    └── plain text    → interrupt(event.text) + append the text to _pending_messages
```

### Full Flow of a Plain-Text Interrupt

```python
# gateway/run.py line 2033-2038
running_agent.interrupt(event.text)      # set the interrupt signal
if _quick_key in self._pending_messages:
    self._pending_messages[_quick_key] += "\n" + event.text  # append
else:
    self._pending_messages[_quick_key] = event.text          # create
```

At the next checkpoint, the agent detects the interrupt signal → stops the current turn → the pending text continues to be processed as input for a new turn.

### Complete Isolation Across Sessions

The key of `_running_agents` is `_quick_key` (composed of platform + user_id + chat_id); different sessions have independent keys:

| Scenario | Interrupted? | Reason |
|------|:---:|------|
| Plain text in the same chat window | ✅ | interrupt() interrupts the current agent |
| /queue in the same chat window | ❌ | enqueued, waits for current to finish |
| Photo in the same chat window | ❌ | auto-enqueued and merged |
| Different chat window / different user | ❌ | different _quick_key, independent threads run in parallel |

Agents of different sessions execute in a thread pool via `run_in_executor`, achieving true parallelism.

## New Capabilities in v0.12.0+ (2026-04-30 ~ 2026-05-13)

### `/handoff` — Cross-Platform Session Transfer (878611a + 00ce5f0 + 373c4d6)

`hermes_cli/commands.py` registers `CommandDef("handoff", ..., "Session", args_hint="<platform>", cli_only=True)`, which hands off the current CLI session in real time to a running messaging platform (Telegram, Discord, etc.).

```text
[CLI session running in the terminal] ─/handoff telegram──► state.db.handoff_state='pending'
                                              ↓
                          gateway _handoff_watcher() background poll (2s)
                                              ↓
                          claim → rebind to the platform adapter → deliver handoff notice
                                              ↓
                                mark completed / failed
```

**Core source** `gateway/run.py:3708-3795`:
- `_handoff_watcher(interval=2.0)`: `asyncio.create_task` at gateway startup, looping to scan `state.db` for sessions with `handoff_state='pending'`
- `_session_db.list_pending_handoffs()` → `claim_handoff(session_id)` → `_process_handoff(row)` → `complete_handoff` / `fail_handoff(session_id, error)`
- Automatically waits for the target platform adapter to be ready before dispatching the handoff notice, avoiding empty delivery

**Design point**: handoff is a **live migration** rather than merely sending a "I switched platforms" notice — the working session on the CLI side (message history, memory, skills, cron) is continued as-is onto Telegram or any other messaging endpoint, so a user can switch from the mac CLI to a phone and keep chatting.

### Telegram `/topic` — Multiple Sessions Within a DM (d6615d8 + d35efb9 + 1381c89 + a7683d0)

Within a private chat, the Telegram forum-topic mechanism enables "multiple parallel sessions within a single DM" — one session per topic, mutually uncontaminated.

```text
private chat                     /topic <name>           Hermes creates forum topic
  └── topic A: session 1   ─────────────────► chat_id + message_thread_id persisted
  └── topic B: session 2                       to source.thread_id
  └── topic C: session 3
```

**Core source** `gateway/platforms/telegram.py:419-422 + 514-585`:

```python
# DM Topics: map of topic_name -> message_thread_id (populated at startup)
self._dm_topics: Dict[str, int] = {}
# DM Topics config from extra.dm_topics
self._dm_topics_config: List[Dict[str, Any]] = self.config.extra.get("dm_topics", [])
```

Routing goes through `_metadata_direct_messages_topic_id()` and the `telegram_dm_topic_reply_fallback` marker:

- The genuine Bot API "Direct Messages topic" goes through `direct_messages_topic_id` metadata
- Hermes's self-created private-chat topic lane is marked `telegram_dm_topic_reply_fallback` and goes through the private topic
- Supergroup forum topics use `message_thread_id`
- **General topic special handling**: when sending, reject `message_thread_id=1`; it must be omitted, otherwise the message is displayed as a "reply to bubble" inside General

**User controls**:
- `/topic <name>` switch/create a topic (validated by the auth gate)
- `/topic off` exit topic mode and return to the main session
- `/topic help` usage
- DM topic binding is persisted via `switch_session`, and rebinds automatically on `/new`
- CASCADE delete: deleting a session also cleans up the associated topic
- rename guard: prevents a topic rename from making the session unfindable
- screenshot debounce: debounce screenshot notifications

See `tests/.../telegram_topic_*.py` for details.

## Relationship with Other Systems

- [[messaging-gateway-architecture]] — Session is a core component of the gateway
- [[multi-agent-architecture]] — interrupt propagation to child agents (`_active_children`)
- [[session-search-and-sessiondb]] — SQLite SessionDB provides FTS5 search
- [[cron-scheduling]] — session origin is used for cron delivery routing
- [[memory-system-architecture]] — expired sessions trigger a memory flush
