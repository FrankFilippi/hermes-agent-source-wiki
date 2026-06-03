---
title: Large Tool Result Handling and Context Protection
created: 2026-04-07
updated: 2026-04-11
type: concept
tags: [architecture, context-management, performance]
sources: [tools/tool_result_storage.py, tools/budget_config.py, run_agent.py]
---

# Large Tool Result Handling and Context Protection

## Design Principles

A tool may return a large result (e.g. `search_files` searching the entire codebase, `terminal` running a long-output command). Putting it directly into the conversation history would rapidly consume the context window. Hermes implements an **intelligent file-spilling mechanism** that saves large results to disk and keeps only a preview.

## Three-Layer Overflow Protection

Large tool results are progressively protected through a three-layer mechanism (`tools/tool_result_storage.py` + `tools/budget_config.py`):

```text
Layer 1: In-tool truncation       — each tool pre-truncates its own output (search_files, etc.)
Layer 2: Per-result persistence   — over 100K chars → written to sandbox disk, context keeps only a 1.5K preview
Layer 3: Per-turn aggregate budget — all results in one turn sum over 200K → the largest spill to disk
```

### Threshold Configuration (`tools/budget_config.py`)

```python
DEFAULT_RESULT_SIZE_CHARS  = 100_000   # Layer 2: per-result persistence threshold
DEFAULT_TURN_BUDGET_CHARS  = 200_000   # Layer 3: per-turn aggregate cap
DEFAULT_PREVIEW_SIZE_CHARS = 1_500     # inline preview size after persistence

# read_file is pinned to ∞ to prevent a "persist → read → re-persist" infinite loop
PINNED_THRESHOLDS = {"read_file": float("inf")}
```

Threshold resolution priority: `PINNED_THRESHOLDS > tool_overrides > registry per-tool > default`

### Layer 2: Per-Result Persistence (`maybe_persist_tool_result()`)

After a tool returns, if the output exceeds the threshold:
1. The full result is written via `env.execute()` to the sandbox's `/tmp/hermes-results/{tool_use_id}.txt`
2. The context content is replaced with a `<persisted-output>` tag containing a 1,500-char preview + the file path
3. The agent can access the full output via `read_file`
4. If the sandbox write fails, it falls back to inline truncation

### Layer 3: Per-Turn Aggregate Budget (`enforce_turn_budget()`)

If within a single turn multiple medium-sized results sum to over 200K chars:
- Sort the not-yet-persisted results in descending order of size
- Spill them to disk one by one until the total drops below the budget

This layer catches the "each individually under the cap but summing over the cap" scenario.

## Context Window Protection

### Preflight Compression

```python
# Before entering the main loop, check whether the loaded conversation history already exceeds the context threshold
if (
    self.compression_enabled
    and len(messages) > self.context_compressor.protect_first_n
                    + self.context_compressor.protect_last_n + 1
):
    # Includes tool schema tokens — with many tools this can add 20-30K+ tokens
    _preflight_tokens = estimate_request_tokens_rough(
        messages,
        system_prompt=active_system_prompt or "",
        tools=self.tools or None,
    )
    
    if _preflight_tokens >= self.context_compressor.threshold_tokens:
        # Compress proactively instead of waiting for an API error
        for _pass in range(3):  # at most 3 passes
            _orig_len = len(messages)
            messages, active_system_prompt = self._compress_context(...)
            if len(messages) >= _orig_len:
                break  # cannot compress further
            if _preflight_tokens < self.context_compressor.threshold_tokens:
                break  # already below the threshold
```

### 413 Error Handling

```python
is_payload_too_large = (
    status_code == 413
    or 'request entity too large' in error_msg
    or 'payload too large' in error_msg
)

if is_payload_too_large:
    compression_attempts += 1
    if compression_attempts > max_compression_attempts:
        return {"error": "Request payload too large: max compression attempts reached."}
    
    # Retry after attempting compression
    messages, active_system_prompt = self._compress_context(...)
    if len(messages) < original_len:
        time.sleep(2)  # brief pause after compression
        restart_with_compressed_messages = True
        break
```

### Context Length Error Detection

```python
is_context_length_error = any(phrase in error_msg for phrase in [
    'context length', 'context size', 'maximum context',
    'token limit', 'too many tokens', 'reduce the length',
    'exceeds the limit', 'context window',
    'request entity too large',  # OpenRouter/Nous 413 safety net
    'prompt is too long',  # Anthropic
    'prompt exceeds max length',  # Z.AI / GLM
])

# Heuristic: Anthropic sometimes returns a generic 400 error
if not is_context_length_error and status_code == 400:
    ctx_len = getattr(self.context_compressor, 'context_length', 200000)
    is_large_session = approx_tokens > ctx_len * 0.4 or len(api_messages) > 80
    is_generic_error = len(error_msg.strip()) < 30
    if is_large_session and is_generic_error:
        is_context_length_error = True  # treat as context overflow

# A server disconnect may also be due to oversized context
if not is_context_length_error and not status_code:
    _is_server_disconnect = (
        'server disconnected' in error_msg
        or 'peer closed connection' in error_msg
    )
    if _is_server_disconnect and approx_tokens > ctx_len * 0.6:
        is_context_length_error = True  # treat as context overflow
```

### 429 Long-Context Tier Error

```python
# Anthropic returns 429 "Extra usage is required for long context requests"
# when the Claude Max subscription does not include the 1M context tier
_is_long_context_tier_error = (
    status_code == 429
    and "extra usage" in error_msg
    and "long context" in error_msg
    and "sonnet" in self.model.lower()
)

if _is_long_context_tier_error:
    _reduced_ctx = 200000  # downgrade to the standard 200K tier
    compressor.context_length = _reduced_ctx
    compressor.threshold_tokens = int(_reduced_ctx * compressor.threshold_percent)
    # do not persist — this is a subscription-tier limit, not a model-capability limit
    compressor._context_probe_persistable = False
```

## Resilient Safe Writes

```python
class _SafeWriter:
    """Transparent stdio wrapper that catches broken-pipe OSError/ValueError"""
    
    def write(self, data):
        try:
            return self._inner.write(data)
        except (OSError, ValueError):
            return len(data) if isinstance(data, str) else 0
    
    def flush(self):
        try:
            self._inner.flush()
        except (OSError, ValueError):
            pass

def _install_safe_stdio() -> None:
    """Wrap stdout/stderr so best-effort console output cannot crash the Agent"""
    for stream_name in ("stdout", "stderr"):
        stream = getattr(sys, stream_name, None)
        if stream is not None and not isinstance(stream, _SafeWriter):
            setattr(sys, stream_name, _SafeWriter(stream))
```

**Why is this needed?**
- In systemd services / Docker containers, the stdout/stderr pipe may be unavailable
- After a sub-agent thread exits, the shared stdout handle may already be closed
- Prevents `OSError: [Errno 5] Input/output error` from crashing the Agent

## Surrogate Character Sanitization

```python
_SURROGATE_RE = re.compile(r'[\ud800-\udfff]')

def _sanitize_surrogates(text: str) -> str:
    """Replace lone surrogate code points with U+FFFD (replacement character)"""
    if _SURROGATE_RE.search(text):
        return _SURROGATE_RE.sub('�', text)
    return text

# Surrogates are invalid in UTF-8 and crash json.dumps() in the OpenAI SDK
def _sanitize_messages_surrogates(messages: list) -> bool:
    """Sanitize surrogate characters in all string content of a message list"""
    found = False
    for msg in messages:
        content = msg.get("content")
        if isinstance(content, str) and _SURROGATE_RE.search(content):
            msg["content"] = _SURROGATE_RE.sub('�', content)
            found = True
    return found
```

**Why is this needed?**
- Pasting rich text from the clipboard (Google Docs, Word) may inject lone surrogates
- This would crash JSON serialization

## Budget Warning Cleanup

```python
_BUDGET_WARNING_RE = re.compile(
    r"\[BUDGET(?:\s+WARNING)?:\s+Iteration\s+\d+/\d+\..*?\]",
    re.DOTALL,
)

def _strip_budget_warnings_from_history(messages: list) -> None:
    """Remove budget-pressure warnings from tool result messages"""
    for msg in messages:
        if not isinstance(msg, dict) or msg.get("role") != "tool":
            continue
        content = msg.get("content")
        if not isinstance(content, str) or "_budget_warning" not in content and "[BUDGET" not in content:
            continue
        
        # Try JSON parsing (the common case)
        try:
            parsed = json.loads(content)
            if isinstance(parsed, dict) and "_budget_warning" in parsed:
                del parsed["_budget_warning"]
                msg["content"] = json.dumps(parsed, ensure_ascii=False)
                continue
        except (json.JSONDecodeError, TypeError):
            pass
        
        # Fallback: remove the pattern from plain-text tool results
        cleaned = _BUDGET_WARNING_RE.sub("", content).strip()
        if cleaned != content:
            msg["content"] = cleaned
```

**Why is this needed?**
- Budget warnings are **turn-scoped** signals and should not leak into replayed history
- GPT-family models interpret them as still-active instructions and avoid calling tools in all subsequent turns

## Superiority Analysis

### Context Savings

| Scenario | Without protection | With protection | Savings |
|------|--------|--------|------|
| Large search output | 100K chars | 1.5K + file reference | ~98.5% |
| Long terminal output | 50K chars | 1.5K + file reference | ~97% |
| Preflight compression | wait for API error | compress proactively | avoids failure |

### Comparison with Other Agent Frameworks

| Feature | Hermes | Cursor | OpenCode |
|------|--------|--------|----------|
| Large-result file-spilling | ✅ Automatic | ✅ Automatic | ❌ Truncate |
| Configurable thresholds | ✅ BudgetConfig | ❌ Fixed | N/A |
| Preflight compression | ✅ | ✅ | ❌ |
| Surrogate sanitization | ✅ | ❌ | ❌ |
| Budget warning cleanup | ✅ | N/A | N/A |
| Safe stdio | ✅ | N/A | N/A |

## Related Pages

- [[context-compressor-architecture]] — Context compression and preflight compression mechanism
- [[parallel-tool-execution]] — Scenarios where parallel tool execution produces large results
- [[model-tools-dispatch]] — Tool results processed through unified formatting

## Related Files

- `tools/tool_result_storage.py` — Three-layer overflow protection (Layer 2 + Layer 3)
- `tools/budget_config.py` — Threshold configuration and priority resolution
- `run_agent.py` — Surrogate sanitization, budget warning cleanup
- `agent/context_compressor.py` — Context compression
