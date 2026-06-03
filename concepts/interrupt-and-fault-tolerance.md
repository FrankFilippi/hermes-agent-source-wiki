---
title: Interrupt Propagation and Fault Tolerance
created: 2026-04-07
updated: 2026-05-18
type: concept
tags: [architecture, reliability, fault-tolerance, interrupt]
sources: [run_agent.py, gateway/run.py, agent/error_classifier.py, agent/credential_pool.py]
---

# Interrupt Propagation and Fault Tolerance

## Design Principles

An Agent may execute long-running tasks (multiple tool calls, sub-agent delegation). Users need to be able to:
1. **Interrupt the current operation** — by sending a new message or pressing Ctrl+C
2. **Handle failures gracefully** — API errors, network disconnects, credential expiry
3. **Recover automatically** — retry, fallback, credential rotation
4. **Detect loops** — repeated failures with the same args / no progress from a read-only tool (new in v0.12.0, see [[tool-loop-guardrails]])

Hermes implements a **multi-layer interrupt and fault-tolerance mechanism**.

## Fault-Tolerance Layers

| Layer | Module | Scope | Trigger |
|---|------|------|------|
| Tool-call loop guardrails | `agent/tool_guardrails.py` | Repeated failures / no progress within a single turn | per-call after_call |
| Iteration budget | `run_agent.py` | Total number of turns | Counter |
| Error classifier | `agent/error_classifier.py` | API-level errors (rate / quota / auth) | Exception classification |
| Fallback chain | `auxiliary_client.py` | Provider switching | Config-driven |
| Credential pool | `tools/credential_pool.py` | Multi-key rotation | Failure / rate limit |
| Compression recovery | `agent/context_compressor.py` | Context compression exception | Inline retry + aux failure notification |

## Interrupt Mechanism

### Interrupt Flag

```python
class AIAgent:
    def __init__(self):
        self._interrupt_requested = False
        self._interrupt_message = None
    
    @property
    def is_interrupted(self) -> bool:
        """Check whether an interrupt has been requested"""
        return self._interrupt_requested
    
    def clear_interrupt(self):
        """Clear the interrupt state"""
        self._interrupt_requested = False
        self._interrupt_message = None
```

### Interrupt Propagation to Sub-agents

```python
# The parent agent can interrupt all sub-agents
def _propagate_interrupt(self):
    with self._active_children_lock:
        for child in self._active_children:
            child._interrupt_requested = True
```

### API Call Interrupt

```python
def _interruptible_api_call(self, api_kwargs: dict):
    """Run the API call on a background thread so the main loop can detect interrupts"""
    
    result = {"response": None, "error": None}
    request_client_holder = {"client": None}
    
    def _call():
        try:
            if self.api_mode == "codex_responses":
                request_client_holder["client"] = self._create_request_openai_client(...)
                result["response"] = self._run_codex_stream(...)
            elif self.api_mode == "anthropic_messages":
                result["response"] = self._anthropic_messages_create(api_kwargs)
            else:
                request_client_holder["client"] = self._create_request_openai_client(...)
                result["response"] = request_client_holder["client"].chat.completions.create(**api_kwargs)
        except Exception as e:
            result["error"] = e
        finally:
            # Clean up the request client
            request_client = request_client_holder.get("client")
            if request_client is not None:
                self._close_request_openai_client(request_client, reason="request_complete")
    
    t = threading.Thread(target=_call, daemon=True)
    t.start()
    
    while t.is_alive():
        t.join(timeout=0.3)  # Check for an interrupt every 300ms
        if self._interrupt_requested:
            # Forcibly close the in-flight HTTP connection
            try:
                if self.api_mode == "anthropic_messages":
                    self._anthropic_client.close()
                    self._anthropic_client = build_anthropic_client(...)
                else:
                    request_client = request_client_holder.get("client")
                    if request_client is not None:
                        self._close_request_openai_client(request_client, reason="interrupt_abort")
            except Exception:
                pass
            raise InterruptedError("Agent interrupted during API call")
    
    if result["error"] is not None:
        raise result["error"]
    return result["response"]
```

### Main Loop Interrupt Check

```python
while api_call_count < self.max_iterations and self.iteration_budget.remaining > 0:
    # Check for an interrupt request
    if self._interrupt_requested:
        interrupted = True
        if not self.quiet_mode:
            self._safe_print("⚠️ Interrupted by user")
        break
    
    # ... normal processing
```

### Streaming API Call Interrupt

```python
def _interruptible_streaming_api_call(self, api_kwargs: dict, ...):
    """Streaming variant, supporting real-time token delivery"""
    
    for chunk in stream:
        if self._interrupt_requested:
            break  # Stop consuming the stream
        
        # ... process chunk
    
    # Cleanup
    if self._interrupt_requested:
        raise InterruptedError("Agent interrupted during streaming")
```

## Fault-Tolerance Mechanisms

### Credential Pool Rotation

```python
def _recover_with_credential_pool(self, *, status_code, has_retried_429, ...):
    """Attempt recovery by rotating through the credential pool"""
    
    pool = self._credential_pool
    if pool is None or status_code is None:
        return False, has_retried_429
    
    if status_code == 402:
        # Billing exhausted — rotate immediately
        next_entry = pool.mark_exhausted_and_rotate(status_code=402, ...)
        if next_entry is not None:
            self._swap_credential(next_entry)
            return True, False
    
    if status_code == 429:
        if not has_retried_429:
            return False, True  # First 429, retry the same credential
        # Second 429, rotate to the next credential
        next_entry = pool.mark_exhausted_and_rotate(status_code=429, ...)
        if next_entry is not None:
            self._swap_credential(next_entry)
            return True, False
    
    if status_code == 401:
        # Try refreshing the current credential
        refreshed = pool.try_refresh_current()
        if refreshed is not None:
            self._swap_credential(refreshed)
            return True, has_retried_429
        # Refresh failed — rotate to the next credential
        next_entry = pool.mark_exhausted_and_rotate(status_code=401, ...)
        if next_entry is not None:
            self._swap_credential(next_entry)
            return True, False
    
    return False, has_retried_429
```

### Fallback Model Chain

```python
# Example configuration
fallback_chain:
  - model: "anthropic/claude-opus-4.6"
    provider: "anthropic"
  - model: "openai/gpt-4o"
    provider: "openrouter"
  - model: "google/gemini-2.5-pro"
    provider: "openrouter"

def _try_activate_fallback(self):
    """Activate the next fallback model"""
    if self._fallback_index >= len(self._fallback_chain):
        return False  # No more fallbacks
    
    fallback = self._fallback_chain[self._fallback_index]
    self._fallback_index += 1
    
    # Switch model/credential
    self.model = fallback["model"]
    self.provider = fallback["provider"]
    # ... rebuild the client
    
    return True
```

### Structured Error Classification (error_classifier.py)

A centralized error classifier introduced on 2026-04-09, replacing the scattered string matching in `run_agent.py`. All API errors are classified into 19 `FailoverReason` values (`agent/error_classifier.py:24-61`), each mapping to a different recovery strategy:

| Error Type | Recovery Strategy |
|---------|---------|
| `auth` | Refresh / rotate credential |
| `auth_permanent` | Still failing after refresh — terminate |
| `billing` | Switch Provider immediately |
| `rate_limit` | Back off, then rotate |
| `context_overflow` | Compress context |
| `payload_too_large` | Compress payload |
| `image_too_large` | Shrink native image and retry |
| `timeout` | Rebuild client + retry |
| `model_not_found` | Fall back to another model |
| `provider_policy_blocked` | Aggregator blocked the only endpoint due to account privacy policy |
| `format_error` | 400 request — terminate or retry after stripping |
| `server_error` / `overloaded` | Retry / back off |
| `thinking_signature` | Invalid Anthropic thinking block signature |
| `long_context_tier` | Downgrade to the 200K standard tier |
| `oauth_long_context_beta_forbidden` | Anthropic OAuth subscription rejected the 1M context beta — retry with the beta turned off |
| `llama_cpp_grammar_pattern` | llama.cpp rejected a `pattern`/`format` regex — retry after stripping it from tools |

The classification result is a structured `ClassifiedError` carrying recovery hints:

```python
@dataclass
class ClassifiedError:
    reason: FailoverReason
    retryable: bool = True
    should_compress: bool = False
    should_rotate_credential: bool = False
    should_fallback: bool = False
```

The retry loop reads these fields directly to make decisions, instead of re-parsing error messages.

#### Priority Matching for xAI Grok Subscription SSE Errors (`agent/error_classifier.py:510-541`)

`classify_api_error` adds a highest-priority pattern block **before** the `status_code` branch, specifically matching xAI Grok subscription permission errors. When xAI returns "do not have an active grok subscription" or "out of available resources"+"grok" via an SSE `type=error` frame (`status_code=None`), the past behavior—because status-code classification was skipped—was to fall through to `unknown` (`retryable=True`), wastefully exhausting `max_retries`. Now such frames are classified directly as `FailoverReason.auth, retryable=False, should_fallback=True`, immediately going to fallback rather than retrying.

### Connection Health Check

```python
def _cleanup_dead_connections(self) -> bool:
    """Detect and clean up dead TCP connections from provider failures"""
    
    # Check for dead connections in the shared connection pool
    cleaned = 0
    for conn in self._connection_pool:
        if not conn.is_healthy():
            conn.close()
            cleaned += 1
    
    return cleaned > 0

# Check before the start of each conversation turn
if self.api_mode != "anthropic_messages":
    try:
        if self._cleanup_dead_connections():
            self._emit_status(
                "🔌 Detected stale connections from a previous provider "
                "issue — cleaned up automatically."
            )
    except Exception:
        pass
```

### Automatic Credential Refresh

```python
def _try_refresh_nous_client_credentials(self, *, force: bool = True) -> bool:
    """Refresh Nous Portal credentials"""
    try:
        creds = resolve_nous_runtime_credentials(
            min_key_ttl_seconds=max(60, int(os.getenv("HERMES_NOUS_MIN_KEY_TTL_SECONDS", "1800"))),
            timeout_seconds=float(os.getenv("HERMES_NOUS_TIMEOUT_SECONDS", "15")),
            force_mint=force,
        )
    except Exception:
        return False
    
    api_key = creds.get("api_key")
    base_url = creds.get("base_url")
    if not isinstance(api_key, str) or not api_key.strip():
        return False
    
    self.api_key = api_key.strip()
    self.base_url = base_url.strip().rstrip("/")
    self._client_kwargs["api_key"] = self.api_key
    self._client_kwargs["base_url"] = self.base_url
    
    return self._replace_primary_openai_client(reason="nous_credential_refresh")

def _try_refresh_anthropic_client_credentials(self) -> bool:
    """Refresh Anthropic credentials (OAuth token rotation)"""
    if self.api_mode != "anthropic_messages" or self.provider != "anthropic":
        return False
    
    try:
        new_token = resolve_anthropic_token()
    except Exception:
        return False
    
    if not isinstance(new_token, str) or not new_token.strip():
        return False
    if new_token == self._anthropic_api_key:
        return False  # No change
    
    self._anthropic_client.close()
    self._anthropic_client = build_anthropic_client(new_token, self._anthropic_base_url)
    self._anthropic_api_key = new_token
    
    # Update the OAuth flag — the token type may have changed
    self._is_anthropic_oauth = _is_oauth_token(new_token)
    return True
```

## Activity Tracking

```python
# Used by the gateway timeout handler and "still working" notifications
self._last_activity_ts: float = time.time()
self._last_activity_desc: str = "initializing"
self._current_tool: str | None = None
self._api_call_count: int = 0

def _touch_activity(self, description: str):
    """Update the activity timestamp"""
    self._last_activity_ts = time.time()
    self._last_activity_desc = description

def get_status(self) -> dict:
    """Get the current status (for timeout detection)"""
    elapsed = time.time() - self._last_activity_ts
    return {
        "last_activity_ts": self._last_activity_ts,
        "last_activity_desc": self._last_activity_desc,
        "seconds_since_activity": round(elapsed, 1),
        "current_tool": self._current_tool,
        "api_call_count": self._api_call_count,
        "budget_used": self.iteration_budget.used,
        "budget_max": self.iteration_budget.max_total,
    }
```

## Auto-Continue After Gateway Restart (2026-04-14)

When the Gateway process is restarted **after the agent has called a tool but before it generates its final reply** (SIGTERM, crash, `drain_timeout`), the session transcript stops on a `role: "tool"` entry. The previous behavior required the user to manually `/retry` (replaying from the start, losing all progress) or say "continue". Now, when the next user message arrives, the Gateway detects that the tail of the history is a tool result and automatically injects a system note:

```
[System note: Your previous turn was interrupted before you could process the
last tool result(s). The conversation history contains tool outputs you haven't
responded to yet. Please finish processing those results and summarize what was
accomplished, then address the user's new message below.]

<the user's new message verbatim>
```

### Implementation (`gateway/run.py:8679-8692`)

```python
# Auto-continue: if the loaded history ends with a tool result,
# the previous agent turn was interrupted mid-work
if agent_history and agent_history[-1].get("role") == "tool":
    message = SYSTEM_NOTE + "\n\n" + message
```

The injection point is in the run_sync closure of `_run_agent()`, **immediately** before `agent.run_conversation()`. The agent sees the full history (including the unprocessed tool results) plus this system note, then continues running—so it first summarizes the earlier work, then handles the user's new message.

### Key Design Points

| Design Decision | Explanation |
|---|---|
| **No schema changes** | No new session flags or persisted fields; purely detects the tail message role |
| **Applies to all restart scenarios** | Covers clean shutdown / crash / SIGTERM / drain timeout |
| **Preserves the user message** | The user's original message still follows the system note and is never lost |
| **Does not trigger for suspended sessions** | If a session is in the suspended state (not a clean shutdown), the history is discarded and the user starts from a blank slate, avoiding erroneous auto-continue of stale content |
| **Reworded shutdown notification** | The notification sent at shutdown was changed from "Use /retry after restart to continue" to "Send any message after restart to resume where it left off"—which is now what is actually accurate |

### Compared to the Old Behavior

```text
Old flow (manual /retry):
  User: "deploy v2.3"
  agent: [calls terminal "kubectl apply"] → [tool result: "deployment started"]
  [Gateway crashes/restarts]
  User: "did it work?"
  → User must manually type /retry to replay the conversation → agent re-runs kubectl apply from scratch (possibly a duplicate deployment!)

New flow (auto-continue):
  User: "deploy v2.3"
  agent: [calls terminal "kubectl apply"] → [tool result: "deployment started"]
  [Gateway crashes/restarts]
  User: "did it work?"
  → Gateway detects the tail is a tool → injects system note → agent sees the tool result + the user's new message
  → agent: "The deployment has started (kubectl apply succeeded). Regarding your question..."
```

**Key safety property**: the old flow's `/retry` would replay side effects (running kubectl apply a second time); the new flow merely has the agent interpret the **already-occurred** tool result, never re-executing it.

## Superiority Analysis

### Comparison with Other Agent Frameworks

| Feature | Hermes | Cursor | OpenCode |
|------|--------|--------|----------|
| User interrupt | ✅ Ctrl+C/new message | ✅ | ✅ |
| Sub-agent interrupt propagation | ✅ | N/A | N/A |
| Credential pool rotation | ✅ Automatic multi-key rotation | ❌ | ❌ |
| Fallback model chain | ✅ Automatic switching | ❌ | ❌ |
| Connection health check | ✅ Automatic cleanup | ❌ | ❌ |
| Automatic credential refresh | ✅ OAuth/token | ❌ | ❌ |
| Activity tracking | ✅ Timeout detection | ❌ | ❌ |

## Configuration Guide

### Environment Variables

```bash
# Nous credential refresh
HERMES_NOUS_MIN_KEY_TTL_SECONDS=1800  # Minimum key TTL
HERMES_NOUS_TIMEOUT_SECONDS=15        # Refresh timeout

# Streaming read timeout
HERMES_STREAM_READ_TIMEOUT=60.0       # Streaming read timeout (seconds)
HERMES_API_TIMEOUT=1800.0             # Total API timeout (seconds)
```

## Checkpoints v2 (v0.13.0+)

`tools/checkpoint_manager.py` (**1638 lines**): state persistence was rewritten as a v2 layout (line 30, 213, 340-362):

- **True pruning** — the `max_snapshots` config (`tools/checkpoint_manager.py:966`) actually evicts old snapshots instead of merely marking them
- **Disk guardrails** — "Checkpoint store exceeded...MB" detection (`tools/checkpoint_manager.py:1097`) stops accumulation immediately once a threshold is exceeded
- **No more orphan shadow repos** — the "ghost shadow git repos" left behind by v1 are now fully reclaimed in v2

Together with the **gateway auto-resume** introduced in the same v0.13.0 release (`gateway/run.py:3543,3565` "Scheduled auto-resume", `:5620 mark_resume_pending`), the overall fault-recovery chain is tighter:

```
gateway process is SIGKILLed
  ↓
checkpoint v2 has already saved the current agent state
  ↓
gateway restarts
  ↓
auto-resume detects the pending session → loads the checkpoint → continues
```

## Three-Layer Defense Against the TLS FD Recycling Race (2026-05-23, PR #29507)

Production incident: `kanban.db` was overwritten by a 24-byte TLS application-data record with no schema changes —
[[kanban-multi-agent-board|kanban DB corruption hardening]] handles the victim side; this section handles the root cause.

### Failure Chain

```
helper calls socket.shutdown(SHUT_RDWR) + socket.close()
                                        ↑ stranger thread (interrupt check / stale-call detection)
releases the FD integer back to the kernel
the kernel recycles the same integer to the kanban dispatcher's next open(kanban.db)
but an httpx worker still holds that FD integer in its SSL BIO cache
the worker's deferred TLS flush writes a 24-byte application-data record
                                  ↓
            written over kanban.db's SQLite header
```

### Layer 1: `force_close_tcp_sockets` Only Shuts Down, Never Closes (commit `e2a7d73`)

`agent/agent_runtime_helpers.py` +55 −18:

- Removes `socket.close()`, **keeping only `shutdown(SHUT_RDWR)`** — safe from any thread (it only sends FIN + interrupts `recv`/`send`, without releasing the FD)
- The owning httpx worker closes through the same Python `socket.socket` object when it unwinds — that object atomically sets `_fd` to -1 before `close(2)`, so there is no FD aliasing window
- The log field `tcp_force_closed=N` keeps its semantics (now counting shutdowns); dashboards / log parsers need no changes

### Layer 2: Cross-Thread client.close() Changed to abort + defer (commit `30c22f1`)

`agent/chat_completion_helpers.py:97-141` (non-streaming) + `:1312-1345` (streaming):

```python
def _set_request_client(client):
    request_client_holder["thread_ident"] = threading.get_ident()
    request_client_holder["client"] = client

def _close_request_client_once(...):
    stranger_thread = (
        request_client_holder.get("thread_ident")
        != threading.get_ident()
    )
    if stranger_thread:
        agent._abort_request_openai_client(request_client, reason=reason)
        # Only shutdown(SHUT_RDWR) the pool sockets + write the deferred_close=stranger_thread marker
        # the holder stays populated → the owning worker's finally does the real close
    else:
        agent._close_request_openai_client(request_client)
        # Normal close
```

The new log field `deferred_close=stranger_thread` distinguishes the two close channels, easing production triage.

### Layer 3: Regression Test (commit `5b6f0b6`)

`tests/run_agent/test_create_openai_client_reuse.py` +12 lines: pins the shutdown-only + thread-aware close contract.

The three layers are independent — rolling back any one will not immediately reopen the advisory. The Kanban side has independently added a `KanbanDbCorruptError` fail-closed path (see [[kanban-multi-agent-board]] §DB corruption hardening), settling in a defense-in-depth posture.

## Streaming Completion Visibility Trifecta (2026-05-24)

Several prior "streaming response silently ends" incidents were fixed and merged on the same day:

### Guardrail Halt Message Pushed to the Client (`38b8d0d` + `186bf25 test`, #30770)

`agent/conversation_loop.py:3478-3486` — when the `tool guardrail halt` branch exits the turn, the original code only appended final_response to messages and did **not** push it to the client via the stream callback. The SSE stream closed silently, and clients like Open WebUI saw an empty finish chunk — indistinguishable from a crash.

```python
# agent/conversation_loop.py:3478-3486
if final_response:
    agent._safe_print(f"\n{final_response}\n")
    if agent.stream_delta_callback:
        try:
            agent.stream_delta_callback(final_response)
            agent.stream_delta_callback(None)
        except Exception:
            pass
break
```

`+49 lines` of new tests (`tests/run_agent/test_tool_call_guardrail_runtime.py`); reverting them fails.

### Plugin `transform_llm_output` Visible After Streaming (5-commit chain)

Previously, when the `transform_llm_output` plugin hook modified `final_response` after streaming had already finished, both the gateway and ACP skipped the final send because of `streamed_message=True` — so the hook's modification was **invisible** to the client.

The fix chain:

| commit | file:line | Change |
|--------|---------|------|
| (head of chain) | `agent/conversation_loop.py:4081, 4100, 4152` | Adds a `_response_transformed` flag; sets it to True when the hook returns a non-empty string; writes it into the result dict |
| `a4ceead` | `gateway/run.py:17044` | The dict returned by `run_sync` is cherry-picked to add a `response_transformed` field |
| `5cb21e3` | `gateway/run.py:17680-17717` + `gateway/stream_consumer.py:196-199` | When `_transformed=True`, the final send is not suppressed, but the streamed message is **edited** in-place (using `stream_consumer.message_id` + `adapter.edit_message(...)`), without sending a duplicate message |
| `7eb6c7f` + `60d20a3` | `acp_adapter/server.py:1537-1544` | `if final_response and conn and (not streamed_message or result.get("response_transformed"))` — only clears the `streamed_message` suppression on the transformed path |

`gateway/stream_consumer.py:196-199` adds a new public property:

```python
@property
def message_id(self) -> str | None:
    """The Discord/chat message ID of the last-sent or edited message."""
    return self._message_id
```

### Partial-Stream `finish_reason=length` Fix (`9140be7` + `20b3703` + `6cafcf9 test`, #30963)

A partial-stream stub from a network interruption previously had `finish_reason="stop"`, triggering the "normal end" path rather than the length-continuation path, so the final segment was dropped.

- `agent/chat_completion_helpers.py:97-141` + `:1312-1345`: text-only partial-stream stubs are forced to `finish_reason="length"`.
- `agent/conversation_loop.py:42-50` has a dedicated prompt template for the continuation path (distinguishing network interruption vs. model-initiated length-truncation), sharing the `length_continue_retries=3` budget and `truncated_response_parts` merging.
- +258 lines of tests pin the contract (the network-error continuation prompt must reach model call #2, with `final_response` stitching the two halves).

## Related Pages

- [[credential-pool-and-isolation]] — Credential pool and rotation mechanism
- [[multi-agent-architecture]] — Sub-agent interrupt propagation and budget isolation
- [[agent-loop-and-prompt-assembly]] — AIAgent interrupt flag and main loop
- [[kanban-multi-agent-board]] — DB corruption hardening (victim-side defense for the FD recycling incident)

### Related Files

- `agent/error_classifier.py` — Structured API error classification (19 FailoverReason values)
- `run_agent.py` — Interrupt mechanism, retry loop
- `agent/credential_pool.py` — Credential pool
- `tools/interrupt.py` — Interrupt tool
- `tools/checkpoint_manager.py` — Checkpoints v2 (state persistence + pruning + disk guardrails)
- `gateway/run.py` — Auto-resume (lines 3543, 3565, 5620)
- `agent/agent_runtime_helpers.py` — `force_close_tcp_sockets` shutdown-only (2026-05-23+)
- `agent/chat_completion_helpers.py:97-141, 1312-1345` — Thread-aware close contract (`_abort_request_openai_client` / `_close_request_openai_client`)
