---
title: Prompt Caching Optimization Architecture
created: 2026-04-07
updated: 2026-05-20
type: concept
tags: [architecture, module, performance, cost-optimization, anthropic]
sources: [agent/prompt_caching.py, agent/agent_init.py, run_agent.py]
---

# Prompt Caching — Anthropic Cache Optimization Architecture

## Overview

Prompt Caching lives in `agent/prompt_caching.py` (79 lines, HEAD) and implements the **Anthropic `system_and_3` caching strategy**, reducing input token cost by roughly 75% across multi-turn conversations.

> **Historical note**: During this period, a long-lived (1h) cross-session prefix cache (`apply_anthropic_cache_control_long_lived`) was experimented with, but it was reverted (#24778) because the volatile tail of the system prompt would change mid-session and break the upstream cache. The current code uniformly uses a single `system_and_3` layout everywhere, and `apply_anthropic_cache_control` is the only public function.

## TTL Tiers (since v0.14.0)

Anthropic supports two TTL tiers:

| Tier | Write cost | Suitable for |
|------|---------|------|
| `5m` (default) | 1.25× normal input price | Ordinary short conversations, between-turn pauses < 5 minutes |
| `1h` | 2× normal input price | Long conversations, between-turn pauses over 5 minutes, cross-session reuse |

Source fact (`agent/prompt_caching.py:42-45`):

```python
def _build_cache_marker(ttl: str = "5m") -> dict:
    """Build a cache_control marker dict for the given TTL ('5m' or '1h')."""
    marker = {"type": "ephemeral"}
    if ttl == "1h":
        marker["ttl"] = "1h"
    return marker
```

How to enable (`agent/agent_init.py:413-422`):

```yaml
# config.yaml
prompt_caching:
  cache_ttl: 1h          # default 5m, known values are only {5m, 1h}
```

> **Cross-session 1h reuse (v0.14.0 highlight)**: When using Claude through Anthropic / OpenRouter / Nous Portal, the prefix consisting of system prompt + skills + memory stays hot in the cache across all sessions for 1 hour. `/new` starts a new session, and the first response begins directly from the warm cache. Background memory review forks also hit the same cache (PR #23828 / #24778 / #25434).

## Architecture Principles

> **Evolution note (2026-05)**: A cross-session 1-hour long-lived prefix cache layout (`feat(prompt-cache)` #23828) was briefly introduced, marking the tools array + stable system prefix separately with `ttl=1h` and splitting the volatile content (timestamps / memory / USER profile) into a separate trailing block. But testing found that the volatile layer changed every turn, causing the **system message bytes to change mid-session**, which instead punched through the upstream cache (OpenRouter / Nous Portal / Anthropic). This long-lived layout was **entirely reverted** by `fix(cache)` #24778, returning to the single `system_and_3` layout described below, and establishing the invariant: **the system prompt is byte-static within a session** — see "System Prompt Byte-Static Invariant" below.

| Strategy | Function | TTL layout | Applicable path |
|------|------|----------|------|
| **`system_and_3`** | `apply_anthropic_cache_control` | All 4 breakpoints at the same TTL (5m or 1h) | Default path (non-long-prefix) |
| **`prefix_and_2`** | `apply_anthropic_cache_control_long_lived` | 1h stable prefix + 5m rolling tail | Claude on Anthropic / OpenRouter / Nous Portal (v2026.5.x+) |

Configurable: `prompt_caching.cache_ttl` (5m default, 1h optional; changed from hardcoded to config since v0.12.0).

## system_and_3: Original Strategy

Anthropic allows marking `cache_control` breakpoints in messages; content before a breakpoint is cached, and on a hit only the cache_read fee is charged (roughly 10% of normal cost). Anthropic limits this to **at most 4 breakpoints**.

| Breakpoint | Position | Cached content | Stability |
|---|---|---|---|
| 1 | System prompt | Identity + platform hints + skills index | Highest (unchanged within turn) |
| 2 | 3rd-from-last non-system message | Early conversation | High |
| 3 | 2nd-from-last non-system message | Mid conversation | Medium |
| 4 | Last non-system message | Most recent conversation | Low (rolls every turn) |

All four breakpoints use the same TTL (5m or 1h), determined by the `cache_ttl` parameter (source `agent/prompt_caching.py:59-89`).

### Rolling Window

```
Turn 1: [system prompt★] [user1★] [assistant1★] [assistant2★]
Turn 2: [system prompt★] [user1] [assistant1] [user2★] [assistant2★] [user3★]
                                       ↑ breakpoint rolls backward
```

★ = cache_control marker. Each new request shifts the breakpoint positions backward.

## prefix_and_2: Cross-Session Long-Prefix Strategy (added in v2026.5.x+)

**Trigger condition**: Claude model and provider is Anthropic, OpenRouter, or Nous Portal (including the Portal-Claude path; since v0.11+, Portal Qwen also takes this path). Branched at `run_agent.py:12472`.

**Core idea**: split the 4 breakpoints into two TTL layers:

| Breakpoint | Position | TTL | Purpose |
|---|---|---|---|
| 1 | End of `tools[-1]` array | **1h** | Cache the entire tools array (Anthropic caches in the order tools → system → messages) |
| 2 | System message `content[0]` (stable prefix block) | **1h** | Cross-session stable prefix (identity + tool descriptions + standard guidance) |
| 3 | 2nd-from-last non-system message | **5m** | Rolling window |
| 4 | Last non-system message | **5m** | Rolling window |

**Key invariants**:
- The system message must be **pre-split** into ordered content blocks, where `block[0]` is the byte-stable cross-session prefix, and subsequent blocks carry context files / volatile suffix. If not split, the whole thing is marked 1h (fallback path, still correct but with reduced hit rate).
- The rolling window shrinks from 3 to 2, freeing up the 4th breakpoint for tools.
- Marking the last dict in tools caches the entire tools array (Anthropic docs: place the marker on the last block you want included in the cache prefix). On the OpenAI-wire boundary, the marker is preserved when OpenRouter/Nous Portal forwards to Anthropic.

Why does this work over OpenAI-wire too? Because the marker field appears directly on the tool / message dict, and OpenRouter and Nous Portal pass this field through transparently; the Anthropic backend ultimately reads it and makes it take effect. The native Anthropic path explicitly converts the marker via `convert_tools_to_anthropic` (`mark_tools_for_long_lived_cache`, lines 178-200).

### Benefits

First session: tools + system prefix are written to the 1h cache. Second session **cold start**: the system prompt and tools array hit cache_read directly (no longer paying normal token cost), saving the bulk of the cost even if the message history is completely different. Hermes guarantees in `prompt_builder` that the prefix block of the system message is byte-stable (under the same user config, block 0 is always the exact same byte stream).

## Core Components

### `_apply_cache_marker`

```python
def _apply_cache_marker(msg, cache_marker, native_anthropic=False):
    # tool role: mark only in native_anthropic mode
    # empty content: mark at the message level
    # string content: convert to [{"type": "text", "text": ..., "cache_control": ...}]
    # list content: add cache_control to the last element
```

Uniformly handles the various message format variants of the Anthropic API (string, object list, tool result).

### `_build_marker`

```python
def apply_anthropic_cache_control(
    api_messages,
    cache_ttl="5m",        # cache TTL: 5 minutes or 1 hour
    native_anthropic=False # whether to use native Anthropic format
):
    """
    1. Deep-copy messages (do not modify original data)
    2. Create the marker with _build_marker(ttl):
       {"type": "ephemeral"} or {"type": "ephemeral", "ttl": "1h"}
    3. Add a breakpoint to the system prompt (if it is the first message)
    4. From the back, find the last 3 non-system messages (breakpoint budget 4 - used) and add breakpoints
    5. Return the marked message list
    """
```

`_build_marker(ttl)` is a standalone helper: by default it returns `{"type": "ephemeral"}`, appending `"ttl": "1h"` only when `ttl == "1h"`. The module has only this one layout (`apply_anthropic_cache_control`); the `apply_anthropic_cache_control_long_lived()` / `mark_tools_for_long_lived_cache()` from earlier versions were removed with #24778.

### 3. Handling Different Roles

### `_mark_system_stable_block`

Marks only the system message `content[0]` (stable prefix block). If the system message is still a single string segment (not split), it degrades to wrapping the whole thing into a single block to mark — still correct, just losing the hit-rate benefit of prefix vs suffix separation.

## Configuration Entry Point

```yaml
# config.yaml
prompt_caching:
  cache_ttl: "5m"   # or "1h"
```

The TTL is controlled by `prompt_caching.cache_ttl` in `config.yaml` (default `"5m"`), accepting only the two Anthropic-supported tiers `"5m"` or `"1h"`; other values are ignored and `"5m"` is retained:

```yaml
# config.yaml
prompt_caching:
  cache_ttl: "5m"   # set to "1h" for long sessions with pauses between turns
```

**Use cases**:
- **5m (default)**: suitable for fast, continuous conversations, with a high cache hit rate
- **1h**: suitable for long intervals between conversations, tolerating higher cache misses (write cost is 2x, vs 1.25x for 5m, but amortizes more favorably over long sessions)

> This `cache_ttl` is the TTL for the **within-session rolling window**. It does not provide cross-session prefix reuse — the briefly-existing `long_lived_prefix` / `long_lived_ttl` config keys were removed with #24778.

## System Prompt Byte-Static Invariant

Hermes invariant: **the system prompt must be byte-static within a session**. In `run_agent.py`, the system prompt is built once on the session's first turn, cached on `self._cached_system_prompt`, and then **replayed verbatim byte-for-byte** on every subsequent turn.

- When continuing a session (the gateway creates a new `AIAgent` for each message), the **stored system prompt** is read back from the session DB rather than rebuilt — rebuilding would re-read the memory changes the model wrote itself, producing a different system prompt and thus punching through the prefix cache.
- The system prompt is sent as a **single content string**, guaranteeing byte stability.

This invariant was established because #24778 diagnosed that: the old long-lived prefix layout split the system prompt into "stable / context / volatile" blocks and re-derived them every turn, and the volatile block (timestamp + memory snapshot + USER profile) changed every turn, causing the system block's sha to flip at minute boundaries during an 8-turn conversation and the turn's `cached_tokens` to drop to 0. Only after reverting to the single-block layout did the within-session cache truly stabilize across every provider.

v2026.5.x: `cache_ttl` is read from `prompt_caching.cache_ttl` in `config.yaml` (`run_agent.py`) and passed to `apply_anthropic_cache_control`; `_build_marker(ttl)` is extracted as a helper. Claude supports cross-session 1h prefix cache on Anthropic / OpenRouter / Nous Portal. OpenRouter additionally has its own response cache — `agent/auxiliary_client.py:build_or_headers()` emits `X-OpenRouter-Cache*` headers from `openrouter.{response_cache, response_cache_ttl}` (enabled by default, 300s).

### `prompt_caching.cache_ttl` Configuration (v0.12.0+)

`agent/prompt_caching.py:51` introduced the `cache_ttl` config option, defaulting to `"5m"`:

```yaml
# config.yaml
auxiliary:
  prompt_caching:
    cache_ttl: 1h         # opt-in 1h tier (Anthropic 2x more expensive but 12x lifespan)
```

Load location: `agent/agent_init.py:475-485` reads the value from `auxiliary.prompt_caching.cache_ttl`; the config stub is in `hermes_cli/config.py:820-822`. Saves money for bursty sessions by keeping the cache warm.

### Cross-Session 1h Claude Prefix Cache (v0.14.0+)

`agent/model_metadata.py:1268` `_CODEX_OAUTH_CONTEXT_CACHE_TTL = 3600  # 1 hour`:

When using Claude through Anthropic / OpenRouter / Nous Portal, the **prefix of system prompt + skills + memory is reused across sessions for 1 hour**:
- The first reply in a `/new` session is fast and cheap, because the previous session's cache is still warm
- Background memory review also consumes the cache, no longer at full price every turn

> Equivalent to extending the "frozen snapshot" mechanism introduced in v0.10.0 to the cross-session dimension: previously multiple turns within one session shared the prefix; now multiple sessions share the same prefix.

## Cost-Benefit

Setting `prompt_caching.cache_ttl: "1h"` in `config.yaml` enables the 1-hour TTL, allowing the system prompt's cache prefix to **hit across sessions**. Covers all three Claude paths: native Anthropic, OpenRouter, and Nous Portal.

`run_agent.py:1455-1470` reads the config (unknown values fall back to `"5m"`), and the effective value is printed in the startup banner: `💾 Prompt caching: ENABLED (<source>, <ttl> TTL)`.

### System Prompt Byte-Stable Within a Session (PR #24778, b06e999)

Previously, a "long-lived prefix layout" was used to squeeze out cache hits (keeping the prefix stable across multiple system prompt rebuilds), but it had high maintenance cost and easily broke hits due to subtle differences. New strategy: **the system prompt is guaranteed byte-static within a session** — i.e., the tools index, skills index, and memory snapshot are all frozen once at session startup and no longer reassembled turn-by-turn. This means:

- No need for the "long-lived prefix" patch / preserve-prefix logic
- A cache hit is equivalent to "the system prompt bytes are completely identical" — more robust, more direct to debug
- Across sessions (in 1h TTL mode), as long as the system prompt + tool schema haven't changed, reuse still works

Original commit message: "kill long-lived prefix layout — system prompt is now byte-static within a session".

Previously (v0.11 and earlier) the TTL was hardcoded; since v0.12.0 it became configurable (PR #15065, salvage of #12659). The 1h TTL is especially useful for **intermittent bursty** sessions (the user leaves for 30 minutes and comes back, the cache hasn't expired).

## Cost Comparison (Illustrative)

Assume the system prompt + tools total 8000 tokens, and each turn's message averages 2000 tokens:

| Scenario | No cache | system_and_3 (5m) | prefix_and_2 (1h prefix) |
|---|---|---|---|
| Single session of 10 turns | 100K tokens | ~30K tokens (hits) | ~28K tokens |
| 1 turn at cold start after 30 minutes | 10K tokens | 10K (cache expired) | **1K cache_read + 2K** |

The real value of prefix_and_2 is at **cold start**: session switch, `/new`, a new process — the first turn can reuse the 1h prefix cache left over from the previous session.

## Design Principles

| Dimension | No cache | Prompt Caching |
|---|---|---|
| System prompt cost | Paid every time | Paid only the first time |
| Early conversation cost | Paid every time | Only cache_read paid on hit |
| Latency | No effect | Reduced on cache hit |
| Code complexity | Low | 79-line pure function |
| Applicable scenario | All models | Anthropic models only |

### Pure Function Design

```python
# No class state, no AIAgent dependency
# Input message list → output marked message list
# Deep copy ensures original data is not modified
```

This makes the cache logic independently testable without affecting the main conversation flow.

## Integration Points and Provider Applicability

Prompt caching is invoked when `run_agent.py` builds the API request:
1. Build the complete message list, inserting `_cached_system_prompt` as a single-string system message at the front
2. If `self._use_prompt_caching` is true → call `apply_anthropic_cache_control(api_messages, cache_ttl=self._cache_ttl, native_anthropic=self._use_native_cache_layout)`
3. Clean up orphaned tool results as a fallback, then send to the API

Whether to enable and which layout to use is decided by `_anthropic_prompt_cache_policy()`, which returns `(should_cache, use_native_layout)`:

| Endpoint | should_cache | Layout |
|---|---|---|
| Native Anthropic (including OAuth subscription) | True | native (marker placed on the inner content block) |
| Claude on OpenRouter | True | envelope (marker placed on the outer message) |
| Claude on Nous Portal | True | envelope (Portal proxies to OpenRouter) |
| Qwen on Nous Portal (e.g. qwen3.6-plus) | True | envelope |
| Alibaba / Qwen family (OpenCode, etc.) | True | envelope |
| Other providers | False | Not cached |

> **TTL limitation for Portal Qwen (#24702)**: Nous Portal Qwen ultimately proxies to Alibaba DashScope, whose Context Cache supports only a single 5-minute ephemeral TTL, so `ttl="1h"` is silently dropped upstream. Therefore Portal Qwen takes the standard `system_and_3` 5m layout — `cache_ttl="1h"` has no effect on it. The 1h TTL truly takes effect only on Anthropic / OpenRouter's Anthropic routing.

## Relationship to Other Systems

- [[prompt-builder-architecture]] — must guarantee the system message `content[0]` is byte-stable, otherwise the 1h prefix cache hit rate drops significantly
- [[provider-transport-architecture]] — `AnthropicTransport` / `ChatCompletionsTransport` pass the marker through during the build_kwargs phase
- [[auxiliary-client-architecture]] — auxiliary models do not use prompt caching (to avoid polluting the main session's prefix cache, and auxiliary tasks are usually one-off)
- [[context-compressor-architecture]] — compression freezes a snapshot to preserve the prefix cache, see the prefix-cache-friendly OpenClaw comparison section
- [[smart-model-routing]] — cache pricing information comes from models.dev
