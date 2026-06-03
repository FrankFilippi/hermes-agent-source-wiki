---
title: Context Compressor Architecture
created: 2026-04-08
updated: 2026-05-31
type: concept
tags: [architecture, module, component, agent, context-compression, partial-compress]
sources: [agent/context_engine.py, agent/context_compressor.py, agent/conversation_compression.py, run_agent.py, hermes_state.py, hermes_cli/partial_compress.py, plugins/context_engine/__init__.py]
---

# Context Compressor — Context Compression Architecture

## Overview

The Context Compressor lives in `agent/context_compressor.py` (1699 lines) and is an **automatic context-window compression** class. When a conversation approaches the model's context limit, it uses an auxiliary LLM (a cheap/fast model) to produce a structured summary of the middle turns, while protecting the head and tail context. The `ContextCompressor` algorithm itself remains in this file.

**Layering note**: the logic that drives compression has been pulled out of `run_agent.py` — `_compress_context` (`run_agent.py:3705`) is now just a forwarder, and the driver functions `compress_context`, `check_compression_model_feasibility`, `replay_compression_warning`, `try_shrink_image_parts_in_messages`, etc., have been extracted into `agent/conversation_compression.py` (556 lines). `agent/context_compressor.py` still holds the `ContextCompressor` algorithm itself.

### Context Engine Pluginization (2026-04-10)

Previously context management had only one mechanism — `ContextCompressor` (summary compression); changing the strategy meant modifying the source. Now a `ContextEngine` ABC has been extracted, `ContextCompressor` has become one implementation of it, and third parties can write plugins to replace it without modifying the Hermes source.

**In essence: the decision of "what to do when the context is nearly full" has gone from hardcoded to pluggable.**

```yaml
# config.yaml — switch with a single line
context:
  engine: "compressor"   # default summary compression; set to a plugin name to switch (e.g. "lcm")
```

**Examples of possible alternative engines:**

| Engine | Strategy | Suitable scenario |
|------|------|---------|
| compressor (built-in) | LLM summary compression | General, default |
| lcm (hypothetical) | Store old conversation in a vector database, semantic retrieval on demand | Very long sessions requiring precise recall |
| sliding-window (hypothetical) | Simple sliding-window truncation, no summary | Low cost, no auxiliary model needed |

**The ContextEngine ABC requires implementing 3 core methods**:
- `name` — engine identifier (property)
- `should_compress(prompt_tokens)` — whether compression is needed
- `compress(messages, current_tokens)` — perform compression, return a new list of messages

**Optional methods**: `on_session_start/end`, `get_tool_schemas` (an engine can expose tools to the agent, e.g. `lcm_grep`), `handle_tool_call`, `update_model`.

**Plugin directory**: `plugins/context_engine/<name>/`, containing `plugin.yaml` + `__init__.py` (implementing `register(ctx)` or exposing a `ContextEngine` subclass).

**Only one engine may be active**, the same "at most one external" constraint as MemoryProvider.

Core idea: **long conversations do not need to discard context — replace old turns with structured summaries while preserving key information.**

### Compression Orchestration Module (agent/conversation_compression.py)

The orchestration logic for compression has been extracted from `run_agent.py` into the standalone module `agent/conversation_compression.py`. This module is responsible for deciding when to trigger compression within the agent loop, calling `ContextCompressor`, handling compression abort and cooldown, and presenting warnings to the user (such as `⚠ Compression aborted`).

## Architecture Principles

### Compression Algorithm

```text
Algorithm flow (v3):
  Phase 1: Cheap preprocessing (purely local, no LLM call, zero token cost)
    ├── Pass 1: MD5 dedup — the same file read 5 times keeps only the latest copy
    ├── Pass 2: Smart Collapse — old tool outputs replaced with informative single-line summaries
    └── Pass 3: tool_call argument truncation — >500 chars truncated to 200
  Phase 2: Determine boundaries
    Protect the head (system prompt + protect_first_n non-system messages) + protect the tail per token budget
  Phase 3: LLM structured summary (only processes the middle part slimmed down by Phase 1)
  Phase 4: Assemble + clean up orphaned tool_call/tool_result pairings
```

#### Comparison of Old (v2) vs New (v3) Execution

**The old version had a single step**: tokens reach the threshold → hand the middle conversation verbatim to the LLM to summarize → replace. The problem is that tool outputs are easily several KB (`npm test` 200 lines, `read_file` reading an entire file), and feeding them all to the LLM to summarize is **itself very token-expensive**; the same file read 5 times keeps all 5 full copies; when compression is ineffective it triggers repeatedly, calling the LLM each time and spinning uselessly.

**The new version has three phases**: Phase 1 is a zero-cost local operation (string hashing, regex replacement, truncation), which often cuts 30-50% of tokens on its own. The data volume for the Phase 3 LLM call is therefore much smaller. Together with the debounce mechanism (stop after 2 consecutive ineffective runs), both the overall number of LLM calls and the input size per call are significantly reduced.

### Evolution History

| Improvement | v1 | v2 | v3 (2026-04-14+) |
|---|---|---|---|
| Summary template | Unstructured | Goal/Progress/Decisions/Files/Next Steps | **Numbered Completed Actions + Active State** (action-log style) |
| Summary update | Regenerated from scratch each time | Iterative update | Iterative update (continue numbering) |
| Tail protection | Fixed message count | Token budget (scaled proportionally) | Same as v2 |
| Tool output pruning | None | Generic placeholder `_PRUNED_TOOL_PLACEHOLDER` | **Smart Collapse**: informative single-line summary generated per tool type |
| Dedup | None | None | **MD5 dedup**: identical tool results keep only the latest copy |
| tool_call arguments | Kept verbatim | Kept verbatim | **>500 chars auto-truncated to 200 chars** |
| Summary budget | Fixed | Scaled by ratio of compressed content | Same as v2, but `max_tokens` lowered from 2× to **1.3×** (anti-bloat) |
| Anti-thrashing | None | None | **2 consecutive compressions <10% → skip**, avoiding the thrashing loop |
| Multimodal messages | May crash | May crash | Skip list content on the dedup/prune path |
| Compression note idempotency | Appended only on first compression | Same as v1 | **Detect if already present** and do not append again |
| Failure cooldown | Fixed 10 minutes | Fixed 10 minutes | **10 minutes for no provider, 60 seconds for transient errors** |
| Tool call integrity | May be lost | _sanitize_tool_pairs fixes orphan pairs | Same as v2 |

## Core Components

### 1. Token Budget Management

```python
class ContextCompressor:
    def __init__(
        self,
        model,
        threshold_percent=0.50,
        protect_first_n=3,        # head protection: see below
        protect_last_n=20,
        summary_target_ratio=0.20,
        ...
    ):
        self.protect_first_n = protect_first_n
        self.context_length = get_model_context_length(model)
        self.threshold_tokens = int(self.context_length * 0.50)  # 50% triggers
        self.tail_token_budget = int(self.threshold_tokens * 0.20)  # tail budget
        self.max_summary_tokens = min(int(self.context_length * 0.05), 12_000)  # summary cap
```

**Scaling design**: both the tail budget and the summary cap are proportional to the model's context window, so large-window models get richer summaries.

**`protect_first_n` (configurable in v2026.5.x)**: `compression.protect_first_n` (default `3`, same-named parameter in `ContextCompressor.__init__`) — beyond the always-protected system prompt, the number of additional leading non-system messages **kept verbatim**; set to `0` to pin only the system prompt. `ContextEngine` also exposes the same-named field.

### 2. Tool Output Pruning (Three-Stage Preprocessing)

`_prune_old_tool_results()` now does three things, all without calling the LLM:

**Pass 1 — MD5 dedup**: identical tool results (>200 chars, non-multimodal) are deduplicated by MD5 hash, keeping only the latest copy, with old copies replaced by:
```
[Duplicate tool output — same content as a more recent call]
```
Typical scenario: repeatedly reading the same file, or repeatedly searching the same pattern.

**Pass 2 — Smart Collapse** (2026-04-14): looks up the tool name + arguments by `tool_call_id` and generates an **informative 1-line summary** to replace the original generic placeholder. Different tools have different templates:

```text
[terminal] ran `npm test` -> exit 0, 47 lines output
[read_file] read config.py from line 1 (1,200 chars)
[search_files] content search for 'compress' in agent/ -> 12 matches
[patch] replace in config.py (1,500 chars result)
[web_search] query='cache control' (5,200 chars result)
[delegate_task] 'refactor auth module' (8,400 chars result)
[memory] save on long-term
```

Compared to the old `_PRUNED_TOOL_PLACEHOLDER`, the summary preserves the **specific command / file path / result size**, so when the model looks at history it still knows "what was done before". Built-in templates cover terminal / read_file / write_file / search_files / patch / browser_* / web_search / web_extract / delegate_task / execute_code / skill_* / vision_analyze / memory / todo / clarify / text_to_speech / cronjob / process; other tools fall through to the generic fallback.

**Pass 3 — tool_call argument truncation**: in an assistant message, if `tool_calls.function.arguments` is longer than 500, it is truncated to the first 200 chars + `...[truncated]`. Fixes the scenario where a call like `write_file(content=50KB)` keeps the arguments themselves occupying the context even after the tool result is pruned.

**Multimodal protection**: all three Passes detect `isinstance(content, list)` and skip multimodal messages, avoiding corruption of image/audio content.

#### Stripping Historical Media (_strip_historical_media, #27189)

Added `_strip_historical_media()` (`context_compressor.py:275-329`), executed as the **last step** of `compress()`. Using the **most recent user message containing an image** as the anchor, it replaces the image parts in all earlier messages with short placeholder text, so that multi-MB base64 image blobs do not have to be re-sent every turn. If no user message contains an image, or the only image-bearing message is the first message (nothing strippable before it), it returns unchanged. Only the modified messages are shallow-copied; the input is never mutated.

### 3. Summary Budget Computation

```python
def _compute_summary_budget(turns_to_summarize):
    content_tokens = estimate_messages_tokens_rough(turns_to_summarize)
    budget = int(content_tokens * 0.20)  # compress to 20%
    return max(2000, min(budget, self.max_summary_tokens))
```

**Design**: the summary budget is proportional to the content to be compressed, but with bounded floor and ceiling.

### 4. Serialization into Summary Text

```python
def _serialize_for_summary(turns):
    """
    Serialize conversation turns into tagged text:
    [TOOL RESULT xxx]: content (truncated to 3000 chars: first 2000 + ... + last 800)
    [ASSISTANT]: content + [Tool calls: tool_name(args), ...]
    [USER]: content (truncated to 3000 chars)
    """
```

**Key point**: it includes tool call names and arguments, allowing the summarizer to preserve specific file paths, commands, and outputs.

### 5. Structured Summary Generation

#### First Compression (v3 action-log template, 2026-04-14)

```text
## Goal
[What the user wants to accomplish]

## Constraints & Preferences
[User preferences, coding style, constraints, important decisions]

## Completed Actions
[Numbered list of actions, each in the format: N. ACTION target — outcome [tool: name]
e.g.:
1. READ config.py:45 — found `==` should be `!=` [tool: read_file]
2. PATCH config.py:45 — changed `==` to `!=` [tool: patch]
3. TEST `pytest tests/` — 3/50 failed: test_parse, test_validate, test_edge [tool: terminal]
Be specific: file paths, commands, line numbers, and results must all be preserved]

## Active State
[Current working state:
- Working directory and branch
- Files modified/created, with a brief note
- Test status (X/Y passing)
- Running processes or servers
- Key environment information]

## In Progress
[Work underway when compression triggered]

## Blocked
[Unresolved blockers/errors, including full error messages]

## Key Decisions
[Important technical decisions and their WHY]

## Resolved Questions
[Questions the user asked and that have been answered — include the answer, so the next agent does not re-answer]

## Pending User Asks
[Questions the user asked but that have not yet been answered]

## Remaining Work
[Unfinished tasks]

## Relevant Files
[Files read/modified/created]

## Critical Context
[Specific values, error messages, configuration details, and other information that must not be lost]
```

#### v2 Summary Template (legacy, kept for comparison)

```text
## Goal
[What the user is trying to accomplish]

## Constraints & Preferences
[User preferences, coding style, constraints, important decisions]

## Progress
### Done
[Completed work — include specific file paths, commands run, results obtained]
### In Progress
[Work currently underway]
### Blocked
[Any blockers or issues encountered]

## Key Decisions
[Important technical decisions and why they were made]

## Resolved Questions
[Questions the user asked that were ALREADY answered — include the answer]

## Pending User Asks
[Questions or requests from the user that have NOT yet been answered]

## Relevant Files
[Files read, modified, or created — with brief note on each]

## Remaining Work
[What remains to be done — framed as context, not instructions]

## Critical Context
[Any specific values, error messages, configuration details]

## Tools & Patterns
[Which tools were used, how they were used effectively, and any tool-specific discoveries]
```

#### v2 → v3 Prompt Item-by-Item Differences

| Section | v2 | v3 | Reason for change |
|------|----|----|----------|
| Completion record | `## Progress > ### Done` free text | `## Completed Actions` enforced numbering + fixed format `N. ACTION target — outcome [tool: name]` | Free text tends to produce vague descriptions ("modified some files"); the numbered format forces the LLM to give specific paths, commands, line numbers |
| Format examples | None | 3 examples given (READ/PATCH/TEST) | Few-shot guidance for the LLM to follow the format |
| Current state | No dedicated section, info scattered in Progress | Added `## Active State` (working dir, branch, modified files, test status, running processes) | A resuming agent most needs "where am I now, what's the state"; the old version had no clear place for this |
| Tool patterns | `## Tools & Patterns` dedicated section | **Removed**, tool info folded into Completed Actions' `[tool: name]` | Tools and operations are inherently bound together; a separate section is redundant and wastes tokens |
| Specificity requirement | "Be specific — include file paths, command outputs, error messages, and concrete values" | "Be CONCRETE — include file paths, command outputs, error messages, **line numbers**, and specific values. **Avoid vague descriptions like 'made some changes' — say exactly what changed.**" | Explicitly prohibits vague descriptions, adds line numbers requirement |
| Iterative update | "ADD new progress. Move from 'In Progress' to 'Done'" | "ADD new completed actions to numbered list **(continue numbering)**. Update 'Active State' to reflect current state. **Remove information only if it is clearly obsolete.**" | "continue numbering" prevents information loss from numbering resets on each compression; "only if clearly obsolete" prevents over-deletion |
| Summary budget | `max_tokens = budget × 2` | `max_tokens = budget × 1.3` | 2× is too loose and bloats the summary; 1.3× is more compact |

**Core design idea**: v2's template gave the LLM too much freedom and produced unstable quality; v3 turns "how to write the summary" from open-ended into fill-in-the-blank via enforced numbering, concrete examples, and explicit prohibitions, making the compression output more predictable and denser in information.

#### Preamble (Role Setup) — Identical Across Both Versions

```text
You are a summarization agent creating a context checkpoint.
Your output will be injected as reference material for a DIFFERENT
assistant that continues the conversation.
Do NOT respond to any questions or requests in the conversation —
only output the structured summary.
Do NOT include any preamble, greeting, or prefix.
```

Inspiration: OpenCode's "do not respond to any questions" + Codex's "another language model" framing. Unchanged across both versions.

#### Iterative Update

When a previous summary exists, the prompt becomes:

```text
PREVIOUS SUMMARY: [old summary]
NEW TURNS TO INCORPORATE: [new turns]

Update the summary, preserving all still-useful old information.
ADD new completed actions to the numbered list (continue numbering).
Move "In Progress" to "Completed Actions" (when done).
Move answered questions to "Resolved Questions".
Update "Active State" to reflect the current state.
Remove information only if it is clearly obsolete.
```

### 6. Adaptive Failure Cooldown Mechanism

```python
_SUMMARY_FAILURE_COOLDOWN_SECONDS = 600   # 10 minutes, for no provider
_TRANSIENT_COOLDOWN_SECONDS      = 60    # 1 minute, for transient errors

def _generate_summary(self, turns):
    if time.monotonic() < self._summary_failure_cooldown_until:
        return None  # skip during cooldown

    try:
        response = call_llm(task="compression", ...)
        self._summary_failure_cooldown_until = 0.0  # reset on success
    except RuntimeError:
        # no provider configured — won't recover on its own for 10 minutes
        self._summary_failure_cooldown_until = time.monotonic() + 600
    except Exception:
        # transient error (timeout/rate limit/network) — short cooldown for quick retry
        self._summary_failure_cooldown_until = time.monotonic() + 60
```

**Design consideration** (2026-04-14 improvement): distinguishes two kinds of failure — `RuntimeError` indicates a configuration problem and takes the 10-minute long cooldown, other exceptions are assumed transient by default and take the 60-second short cooldown, letting compression recover more quickly from brief faults.

#### Abort Compression on Summary Failure (abort-on-summary-failure, #28102/#28117)

The `ContextCompressor` constructor adds an `abort_on_summary_failure` flag (default `False`, `context_compressor.py:526`):

- **`True`** — when summary generation fails, compression **aborts entirely**: the original messages are returned unchanged, and `_last_compress_aborted=True` is set. The conversation is **frozen** until the next `/compress` or `/new`.
- **`False` (legacy default)** — insert a static "summary unavailable" placeholder and discard the middle window.

The configuration flag is `compression.abort_on_summary_failure` (default `False`). The caller `agent/conversation_compression.py` presents a `⚠ Compression aborted` warning; the `force` flag clears the cooldown, so that the user's `/compress` retry after an aborted automatic compression takes effect immediately.

### 6b. Anti-Thrashing Protection (Anti-Thrashing, 2026-04-14)

```python
def should_compress(self, prompt_tokens=None) -> bool:
    if tokens < self.threshold_tokens:
        return False
    # 2 consecutive compressions saved <10%, skip this one
    if self._ineffective_compression_count >= 2:
        logger.warning(
            "Compression skipped — last %d compressions saved <10%% each. "
            "Consider /new to start a fresh session, or /compress <topic> ..."
        )
        return False
    return True
```

After each compression, the actual savings percentage is computed from `saved_estimate / display_tokens`:
- `>= 10%` → reset `_ineffective_compression_count = 0`
- `< 10%`  → `_ineffective_compression_count += 1`

**The problem it solves**: in some scenarios (tail + head + the summary itself are already large), compression can only squeeze out 1-2 messages, triggering every turn with almost no effect, forming a compression-thrashing loop. After two consecutive ineffective runs it gives up and prompts the user to handle it manually with `/new` or `/compress <topic>`.

### 7. Tool Call Pair Integrity Guarantee

```python
def _sanitize_tool_pairs(messages):
    """
    Fix orphaned tool_call / tool_result pairs after compression:
    
    Failure mode 1: the assistant tool_call corresponding to a tool result's call_id was removed
    → API error "No tool call found for function call output..."
    → Solution: delete the orphaned result
    
    Failure mode 2: the assistant has tool_calls but the corresponding result was dropped
    → API error "every tool_call must be followed by a tool result..."
    → Solution: insert a stub result "[Result from earlier conversation]"
    """
```

**Importance**: not fixing this would cause the API to reject the entire message list, failing compression.

### 8. Boundary Alignment

```python
def _align_boundary_forward(messages, idx):
    """If the boundary lands on a tool result, push forward to a non-tool message"""

def _align_boundary_backward(messages, idx):
    """If the boundary lands in the middle of a tool call/result group, pull back to fully include the group"""
```

**Preventing data loss**: avoids splitting an assistant + tool_results group, which would otherwise cause `_sanitize_tool_pairs` to remove the trailing orphaned result, causing silent data loss.

**v0.10.0 fix**: added the `_ensure_last_user_message_in_tail()` method, called at the end of `_find_tail_cut_by_tokens`, ensuring the **last user message always stays in the tail**. Previously, in some scenarios, compression would push the user's active task instruction into the summary region, causing the agent to lose the current task context, stall, or repeat already-completed work (#10896).

### 9. Tail Token Budget Protection

```python
def _find_tail_cut_by_tokens(messages, head_end, token_budget):
    # Hard floor: protect at least 3 tail messages
    min_tail = min(3, n - head_end - 1)
    
    # Soft ceiling: allow 1.5× budget overshoot to avoid cutting in the middle of a huge message
    soft_ceiling = int(token_budget * 1.5)
    
    # Accumulate backward from the end until exceeding soft_ceiling and min_tail is met
    # If the budget can't cover min_tail → fall back to n - min_tail (force-protect 3)
    # If the budget covers everything → force a cut after the head, ensuring compression still runs
```

Key change (2026-04-09): moved from fixed message-count protection to a **token budget + hard floor min_tail=3**, which is more reasonable for both long and short messages.

**Head protection configurable**: the number of protected head messages `protect_first_n` is now a configurable item (default `3`), meaning the number of non-system messages protected beyond the system prompt, adjustable via `compression.protect_first_n` in `config.yaml`.

**Historical media stripping**: after compression completes, `_strip_historical_media()` is called to strip historical multimodal content (base64 images, etc.) outside the summary region, preventing old screenshots from continuously occupying context tokens.

### 10. Summary Role Selection

```python
# When inserting the summary message, choose an appropriate role to avoid consecutive same roles
if last_head_role in ("assistant", "tool"):
    summary_role = "user"
else:
    summary_role = "assistant"

# If the chosen role conflicts with the tail, try flipping
# If both roles would cause a conflict → merge into the first tail message
```

## Context Management Panorama

### Unlimited-Turn Conversation

Hermes **does not limit the number of conversation turns**. There is no `max_history`, no fixed-turn truncation. The full conversation history is kept in memory and sustained by the compressor's looped compression:

```text
Conversation starts → messages accumulate → reach 50% of context window → auto-compress
                                              │
                                        prune + summarize + reassemble
                                              │
                                        keep accumulating → reach 50% again → compress again → ...
```

In theory the conversation can go on indefinitely. Each compression generates an iteratively-updated summary, not a from-scratch re-summary.

### Session Splitting

Compression **splits the session**, in order to preserve the full original messages for later retrieval via `session_search`.

```text
Before compression:
  session "abc" (DB already has msg 0-49 full original messages)
  in memory, msg 2-40 are about to be compressed into a summary

After compression:
  session "abc" (ended, reason="compression")
    → msg 0-49 fully preserved in DB ← session_search can find original content

  session "abc-2" (new, parent_session_id="abc")
    → summary + tail messages + subsequent new messages
    → _last_flushed_db_idx reset to 0

Multiple compressions form a chain:
  abc → abc-2 → abc-3 → ...
  each segment is complete, lineage maintained via the parent_session_id chain
```

**Why not replace in place?** If the compressed messages were written back over the same session, the DB would have original messages in the first half and a summary in the second half, and session_search would find inconsistent data. Splitting guarantees each session segment is complete and internally consistent.

### Message Persistence Mechanism

Messages are **not written to the DB one by one in real time**, but flushed in batches at exit points:

```python
def _flush_messages_to_session_db(self, messages, conversation_history):
    # Incremental write: start from the last watermark, write only new messages
    flush_from = max(start_idx, self._last_flushed_db_idx)
    for msg in messages[flush_from:]:
        db.append_message(session_id, role, content, ...)
    self._last_flushed_db_idx = len(messages)  # update watermark
```

**Trigger timing** (20 call sites in the code, covering all exit paths):

| Scenario | Guarantee |
|------|------|
| Conversation completes normally | ✅ written |
| API error max retry exhausted | ✅ written before giving up |
| User interrupt (Ctrl+C) | ✅ written before interrupting |
| Interrupted while waiting on rate limit | ✅ written |
| 413/context overflow compression failure | ✅ written |
| Tool execution exception | ✅ written |
| All fallback providers fail | ✅ written |

**Watermark prevents duplicates**: `_last_flushed_db_idx` records the already-written position. Even if multiple exit paths call `_persist_session()` repeatedly, the same message is not written twice (fixed issue #860).

```text
First flush:  messages[0:15] → DB,  watermark = 15
Second flush: messages[15:23] → DB, watermark = 23
Third flush:  messages[23:23] → skip (no new messages)
```

## Design Superiority

### Comparison with Discarding Old Messages

| Dimension | Discard old messages | Context Compressor |
|---|---|---|
| Information retention | Fully lost | Structured summary preserves key information |
| Continuity | Agent forgets completed work | Knows progress and decisions |
| File tracking | Lost | Lists relevant files |
| Iterative update | N/A | Summary can be iteratively updated |
| User experience | Agent repeats work | Agent picks up from the summary |

### Cost-Effectiveness

Compression uses an **auxiliary LLM** (a cheap model such as Gemini 3 Flash), not the main conversation model. Typical scenario:
- Auxiliary model cost: $0.01-0.05 per compression
- Cost of avoided repeated work: far exceeds the compression cost
- Context savings: 30-70%

## Configuration and Operation

### Configuration Parameters

```yaml
# config.yaml
compression:
  summary_provider: auto      # or openrouter, nous, custom
  summary_model: ""           # empty = auto-select
  threshold_percent: 0.50     # triggers at 50% context usage
  protect_first_n: 3          # number of non-system head messages protected beyond the system prompt; 0 = protect only the system prompt
```

> **Auxiliary compression model context length detection (2026-05-13 fix)**: when `auxiliary.compression.provider` is `auto`, the compression model reuses the main model's provider/base_url. `_check_compression_model_feasibility` now forwards `custom_providers` to the auxiliary compression model's `get_model_context_length()` call, so that per-model `context_length` overrides (such as 196608 for minimax-m2.7 on NVIDIA NIM) also take effect for the auxiliary model, no longer falling back to the models.dev value (`fix(auxiliary): forward custom_providers ...`).

### Environment Variables

```bash
# Set a specific model for the compression task
export AUXILIARY_COMPRESSION_MODEL=claude-haiku-4-5
export CONTEXT_COMPRESSION_PROVIDER=openrouter
```

### Runtime State

```python
compressor.get_status()
# Returns: {
#   "last_prompt_tokens": 45000,
#   "threshold_tokens": 65536,
#   "context_length": 131072,
#   "usage_percent": 34,
#   "compression_count": 2
# }
```

## Comparison with OpenClaw's (Claude Code) Compression Mechanism

OpenClaw's compression implementation lives in `src/agents/compaction.ts` and adopts a **chunked summarization** strategy, in sharp contrast to Hermes' **three-stage preprocessing + single-pass summary**.

### Overall Architecture Differences

| Dimension | Hermes v3 | OpenClaw |
|------|-----------|----------|
| Overall strategy | Local preprocessing → boundary division → single-pass LLM summary | Chunking + multiple LLM summaries (two paths, see below) |
| Number of LLM calls | **1** (only on the slimmed-down middle part) | **Multiple** (rolling N times, or parallel N+1 times) |
| Preprocessing | MD5 dedup + Smart Collapse + argument truncation (zero token) | `stripToolResultDetails()` removes tool details (lightweight) |
| Chunking | No chunking, head-middle-tail three segments | Two chunking strategies (see below) |

OpenClaw actually has two compression paths (`src/agents/compaction.ts`):

- **`summarizeChunks` (rolling)**: chunks by token cap, processed serially — chunk1's summary is passed in as chunk2's `previousSummary`, rolling forward step by step. N LLM calls.
- **`summarizeInStages` (parallel + merge)**: `splitMessagesByTokenShare()` splits into N chunks (default `DEFAULT_PARTS=2`), each chunk summarized independently, finally merged using `MERGE_SUMMARIES_INSTRUCTIONS`. N+1 LLM calls.

### Summary Template Comparison

**Hermes v3 (11 sections):**

```
Goal / Constraints & Preferences / Completed Actions (numbered + format) /
Active State / In Progress / Blocked / Key Decisions /
Resolved Questions / Pending User Asks / Relevant Files /
Remaining Work / Critical Context
```

**OpenClaw (5 sections):**

```
Decisions / Open TODOs / Constraints/Rules /
Pending user asks / Exact identifiers
```

The Hermes template is more detailed (Active State, Relevant Files, numbered Completed Actions), while the OpenClaw template is more concise but has an `Exact identifiers` section that explicitly requires preserving literal values such as IDs/URLs/hashes/ports.

### Item-by-Item Comparison

| Dimension | Hermes v3 | OpenClaw |
|------|-----------|----------|
| Action record | `Completed Actions` numbered list `N. ACTION target — outcome [tool: name]` | No dedicated section, folded into Decisions |
| Runtime state | `Active State` (branch, test status, running processes) | None |
| Exact value retention | `Critical Context` section | `Exact identifiers` section (IDs/URLs/hashes/ports) |
| Unanswered question tracking | `Pending User Asks` + `Resolved Questions` (distinguishes answered/unanswered) | `Pending user asks` (tracks only unanswered) |
| File tracking | `Relevant Files` dedicated section | None, relies on Exact identifiers to preserve paths |
| Quality validation | None (trusts LLM output) | `auditSummaryQuality()` checks 5 sections, retries on failure, fallback to a generated skeleton |
| Iterative update | "continue numbering" continues the old summary's numbering | `previousSummary` passed to the next chunk |
| Summary cap | Compressed content × 0.2, capped at 12K tokens | Hard 16,000 characters |
| Debounce | 2 consecutive <10% → skip | 6 skip-reason categories (`already_compacted_recently`, etc.) |
| Failure handling | RuntimeError 600s / transient 60s cooldown | 15-minute safety timeout + 3 retries + structured fallback |
| Tool pair repair | `_sanitize_tool_pairs()` patches orphan pairs | `repairToolUseResultPairing()` deletes orphans |
| Tail protection | dynamic token budget + hard floor of 3 | `DEFAULT_RECENT_TURNS_PRESERVE=3` (cap 12) |
| Multilingual | No special handling | "Write summary in the primary language" |

### Each Has Its Strengths

**Hermes advantages:**
- Local preprocessing (MD5 dedup + Smart Collapse) cuts 30-50% of tokens before the LLM; OpenClaw has no such layer
- Single LLM call, only 1 regardless of conversation length
- More detailed template (11 sections vs 5), the resuming agent gets richer context

**OpenClaw advantages:**
- A quality-validation loop (review → retry → fallback skeleton), which Hermes lacks
- The chunking strategy naturally accommodates very long conversations (a single LLM input window is limited; chunking avoids overflow)
- The `Exact identifiers` section explicitly preserves key literal values
- Finer skip-reason categorization (6 reasons), helpful for debugging

## Interaction with Prompt Caching

Anthropic's prompt caching is most effective on the system prompt prefix. The compression strategy coordinates with caching:

1. **Keep the system prompt unchanged** — maximize cache hits
2. **Compress only the conversation history** — the message portion is mutable
3. **Use the same system prompt structure** — stable cache key

## Triggering in the Agent Loop

The agent-loop logic that drives compression now lives in `agent/conversation_loop.py` (no longer in `run_agent.py`):

```python
while api_call_count < max_iterations and iteration_budget.remaining > 0:
    # check token budget
    if token_usage > threshold:
        compressed = compressor.compress(messages, current_tokens=token_usage)
        messages = [system_prompt] + [compressed] + recent_messages
```

## v2026.4.30+ Resilience Enhancements

- **Retry on main model before giving up on unknown errors** (PR #16774) — when aux compression reports an unknown error, it does not fail immediately, but first retries the summary once with the main model before deciding whether to surface a failure to the user
- **Proactively notify the user on aux model failure** (PR #16775) — even if the main fallback saves the day, the user is surfaced the aux failure (previously errors were silently swallowed, so the user couldn't see that aux configuration had a problem)
- **Multimodal token estimation switched to text-char sum** (PR #16369) — `_find_tail_cut_by_tokens` no longer tries to decode image base64 to estimate tokens, avoiding PIL memory blowups; images are estimated by their placeholder text's character count
- **Aux head budget reserves system + tools headroom** (PR #15631) — when the aux model binds the threshold, it leaves room for system + tools, preventing an over-long compression prompt from triggering the aux's own ctx limit
- **`/compress` wrapped in `_busy_command`** (PR #15388) — blocks the user from continuing to type during compression, avoiding a race condition

## 2026-05-31 Increment — `/compress here [N]` Boundary Awareness + Compressor Four-Fix

### `/compress here [N]` — User Selects Compression Boundary (#35048, commit `bcc830100`)

Inspired by Claude Code Rewind "Summarize up to here" (v2.1.139, Week 20). Adds a **user-selected compression boundary** subcommand on top of the existing `/compress` family:

- `/compress here [N]` — summarize everything except the last `N` exchanges, keeping the last `N` verbatim (default `N=2`). Equivalent to `/compress --keep N`.
- Bare `/compress` (full compress) and `/compress <focus>` (focus compress) behavior is unchanged.

#### New Module `hermes_cli/partial_compress.py` (235 lines)

| Function | Line | Responsibility |
|---|---|---|
| `parse_partial_compress_args(raw_args)` | `:55` | Parse `here [N]` / `--keep N` |
| `_coerce_keep(value)` | `:111` | N → int |
| `split_history_for_partial_compress(messages, keep_last)` | `:124` | Split head / tail by exchange boundary |
| `rejoin_compressed_head_and_tail(summary_msg, tail)` | `:180` | **seam-alternation guard**: merge any illegal `user → user` / `assistant → assistant` adjacency |

#### Routing

- `cli.py:10006-10019` — routes the `here [N]` path to the `partial_compress` module, reusing the existing `_compress_context` session-rotation / lock mechanism.
- `gateway/run.py` — registers the same path in parallel.

**Why is a seam guard needed?** After the head is summarized it becomes a single assistant message, and the tail's first message is still an assistant (a continuation of a string of tool turns), so the join would have an illegal `assistant → assistant`. The guard inserts a minimal placeholder user message at the junction to keep role alternation intact.

Tests: 12 helper unit + 5 CLI integration + E2E (including interleaved tool-calls, degenerate seams, multimodal tail, real handler path).

### Compressor Four-Fix (2026-05-29 ~ 30)

| commit | Topic |
|---|---|
| `42bbd221e` (#35344) | **strip stale handoff prefix on resume** — `_strip_summary_prefix` only matched the "current / legacy" two literal SUMMARY_PREFIX forms; prefixes from earlier versions remained in the body after resume, and the old "resume exactly from Active Task" instruction hijacked the new turn's reply. Changed to support multi-version prefix history stripping, reconciling the #26290 + #32787 dual fixes. |
| `56b8dccf2` | **treat unanswered user questions as Active Task** — the template originally described Active Task as "task assignment / request", so when the summary LLM saw a user **question** (rather than an explicit task) it wrote `'None'`, causing the next turn to lose its continuation focus. Change: an unanswered question is also an Active Task. |
| `020601d41` | **drop conflicting 'resume Active Task' directive** — SUMMARY_PREFIX contained two mutually exclusive instructions at once ("as background reference, do not respond" vs "resume from Active Task"); the second was deleted. |
| `e38b0b55d` + `9dbc3722a` | **avoid repeat preflight compaction from rough estimates** — the preflight rough estimate triggered compaction back and forth near the threshold boundary. Added monotonic clamping + a StopIteration test fix. |

### Status Bar Token Sentinel Clamp (`f2d4cf4f7`, #35858)

`fix(cli): clamp post-compression token sentinel in status bar`:

- The status bar reads `context_compressor.last_prompt_tokens`, originally protected only by `or 0` for 0/None.
- The instant compression completes, the sentinel can be negative (a brief state). `or 0` doesn't cover that. Changed to `max(0, value or 0)`.

### docs: Compression Threshold Source (`860cf28da`, #35099)

`docs: clarify compression threshold is derived from the main model's context window`:

- The docs originally hinted "you can adjust the compression threshold" but didn't explain that this value is derived from the **main model's** context window.
- Added a note: before adjusting the threshold, check the main model's context length; switching the main model recomputes it automatically.

---

## ABC Compliance Fix (2026-05-23 ~ 24, `8b2adea` + `dcbcdd6`)

- `agent/context_compressor.py:+7` — ABC compliance: the `total_tokens` property and the `api_mode` field aligned with the `ContextEngine` ABC.
- `agent/context_engine.py:+1` — ABC interface synced.
- `agent/conversation_loop.py` — 4 `update_model()` calls supplemented with the `api_mode` parameter: long_context failover and probe stepping.
- `agent/agent_runtime_helpers.py` — the rollback restore path also passes `compressor_api_mode`.
- `agent/chat_completion_helpers.py` — the fallback activation path also passes it.
- 31 root-logger calls (`logging.warning/error/info`) across 5 files switched to the module logger (`logger.warning/error/info`), respecting module-level log filtering.

Accompanied by `tests/agent/test_last_total_tokens.py:+22` and `tests/run_agent/test_plugin_context_engine_init.py` regressions.

## Relationship to Other Systems

- [[auxiliary-client-architecture]] — compression calls via `call_llm(task="compression")`
- [[smart-model-routing]] — uses get_model_context_length() to obtain the context window
- [[prompt-builder-architecture]] — compressed messages are passed to the prompt builder to rebuild the prompt
- [[prompt-caching-optimization]] — the compression strategy coordinates with prompt caching
- [[large-tool-result-handling]] — tool output pruning shares the same philosophy as large-result handling
- [[session-search-and-sessiondb]] — after session splitting, original messages are preserved in the DB for retrieval
- [[memory-system-architecture]] — the `on_pre_compress` notification before compression (the `flush_memories` tool was removed in v2026.4.30)
