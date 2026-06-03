---
title: Session Search and SessionDB
created: 2026-04-07
updated: 2026-05-31
type: concept
tags: [session-search, session-store, memory, architecture, state-db, fts5-degrade, mid-session-model-switch]
sources: [hermes_state.py, tools/session_search_tool.py]
---

# Session Search and SessionDB

> **2026-05-29 increment (hermes-agent `689ef5e2`)**:
>
> `perf(state): merge FTS5 segments on VACUUM + add 'hermes sessions optimize'` (commit `38695254f`) lands index-maintenance capability:
>
> - `hermes_state.py:3267` adds `def optimize_fts(self) -> int:` — merges FTS5 segments (`INSERT INTO ...(fts) VALUES('merge', N)` incremental merge), shrinking the index and speeding up queries; returns the index count (`refactor(state): return FTS index count from vacuum()`, `904c0b479`)
> - `hermes_state.py:3306` adds `def vacuum(self) -> int:` — runs `optimize_fts()` first, then `VACUUM`, returning the space to the OS
> - CLI adds `hermes sessions optimize` (`hermes_cli/main.py:13414` help, `:13596-13598` execution entry point)
> - Reliability: a transient EIO no longer silently downgrades WAL to DELETE (`fix(state): never silently downgrade WAL to DELETE on transient EIO`, `5c49cd0ed`)
>
> This works together with the existing `vacuum()` / `maybe_auto_prune_and_vacuum()` (see "Automatic Pruning + VACUUM at Startup" below): this round's `optimize_fts()` actually merges FTS5 segments (VACUUM itself does not touch FTS5), and `vacuum()` chains the two steps together. See [[2026-05-29-update#6-sessiondb-fts5-段合并--hermes-sessions-optimize]] for details.

## Overview

`session_search` provides **cross-session conversation recall**, using SQLite FTS5 full-text search. The tool was rewritten via #27590 into a **single-shape tool**, which **makes no LLM calls** — each mode returns real messages directly from the DB (`tools/session_search_tool.py:23`).

## Since v0.13.0+: the SQLite `state.db` is the **single source of truth** for gateway messages

A series of post-v0.14.0 commits removed the gateway's historical dual-storage path:

```
33a3cf532  docs(sessions): state.db is canonical for gateway messages
9d793e8e5  docs(session-log): state.db is canonical; ~/.hermes/sessions/ is legacy
b4b118c20  refactor(gateway): drop _append_to_jsonl from mirror
351fdcc6e  refactor(gateway): stop writing JSONL in append_to_transcript / rewrite_transcript
971cfaa38  refactor(yuanbao): migrate recall to load_transcript()
024a8e3ee  refactor(gateway): drop JSONL fallback in load_transcript
1d27be0ff  test(gateway): pin SQLite-only load_transcript behaviour
ce2678518  refactor(session-log): delete _save_session_log and all callers
eeb747de2  feat(sessions): opt-in per-session JSON snapshot writer
```

Meaning:

- The **authoritative source for gateway message transcripts** is always `~/.hermes/state.db`.
- `~/.hermes/sessions/*.json` is now **legacy**, and hermes **no longer actively writes** it. Existing directories are not automatically cleaned up.
- If you still want JSON snapshots (for external tools to consume), enable the **opt-in per-session JSON snapshot writer**.
- `platform_message_id` is now persisted to `state.db` (commit `31a0100`); platforms like yuanbao use this to recall precisely by message ID.

> This is the cleanup that has been ongoing throughout v2026.4: previously every message write had to transcribe to both SQLite + JSONL, which carried a risk of inconsistency (JSONL truncation / lock contention). Now there is only one source of truth.

## SessionDB

```python
# hermes_state.py
class SessionDB:
    """SQLite session store, supporting FTS5 search"""
    
    def __init__(self, db_path: str):
        # Create the session table and the FTS5 virtual table
        ...
    
    def save_session(self, session_id, messages, ...):
        """Save the session to the database"""
    
    def search_sessions(self, query, ...):
        """FTS5 full-text search"""
```

## FTS5 Search

Efficient full-text search is implemented using SQLite's FTS5 extension. Hermes maintains **two** FTS5 virtual tables (`hermes_state.py`):

```sql
-- Main table (unicode61 tokenizer, covers content + tool_name + tool_calls)
CREATE VIRTUAL TABLE messages_fts USING fts5(...);

-- Trigger indexes the content:
-- COALESCE(content, '') || ' ' || COALESCE(tool_name, '') || ' ' || COALESCE(tool_calls, '')
```

```sql
-- Trigram table (v2026.4.30+, for CJK / Thai etc. substring queries)
CREATE VIRTUAL TABLE messages_fts_trigram USING fts5(
    content,
    tokenize='trigram'
);
```

Search syntax supports:
- **Keyword OR** — `elevenlabs OR baseten`
- **Phrase match** — `"docker networking"`
- **Boolean logic** — `python NOT java`
- **Prefix match** — `deploy*`

### Trigram FTS5 Index (CJK search, v2026.5.x)

The default `unicode61` tokenizer splits Chinese/Japanese/Korean text into **single-character** tokens, breaking phrase/substring matching. `hermes_state.py` adds a `messages_fts_trigram` virtual table (`FTS_TRIGRAM_SQL`, `tokenize='trigram'`), which indexes by overlapping 3-byte sequences, so substring queries in **any script** can match — replacing the previous `LIKE` fallback for CJK.

```sql
CREATE VIRTUAL TABLE messages_fts_trigram USING fts5(
    content, ..., tokenize='trigram'
);
```

Schema migration **v10** creates the table and backfills existing rows, and **v11** re-indexes to cover `tool_name` / `tool_calls`. Companion insert/delete/update triggers mirror the `messages` table.

## Session Search Tool

`session_search` is a **single-shape tool**, with no explicit `mode` parameter — the three modes are inferred from the arguments passed in (`tools/session_search_tool.py:378-390`):

```python
def session_search(
    query: str = "",
    role_filter: str = None,   # default "user,assistant"
    limit: int = 3,            # clamped to [1,10]
    session_id: str = None,
    around_message_id: int = None,
    window: int = 5,           # clamped to [1,20]
    sort: str = None,          # "newest" / "oldest"
):
    """
    Discovery: pass query
    Scroll:    pass session_id + around_message_id
    Browse:    pass nothing
    """
```

### Mode 1: DISCOVERY (pass `query`)

```text
FTS5 search → dedupe by lineage root → return top-N hits:
- snippet
- a window of ±5 messages around the anchor (the anchor is marked)
- bookend_start (the first 3 user+assistant messages of the session)
- bookend_end (the last 3)
No LLM summary, zero LLM cost
```

### Mode 2: SCROLL (pass `session_id` + `around_message_id`)

```text
Returns ±window messages centered on the anchor (clamped to [1,20], default 5):
- rejects anchors within the current session's lineage
- transparently rebinds a parent to the child lineage
- no FTS5, no bookends
```

### Mode 3: BROWSE (pass no arguments)

```text
Returns recent sessions in reverse chronological order (title, preview, timestamp):
- excludes child / delegation sessions
- excludes sessions with HERMES_SESSION_SOURCE=tool
Zero LLM cost, returns instantly
```

## Search Tips

```text
When searching, join keywords with OR for the best results:
  elevenlabs OR baseten OR funding

FTS5 defaults to AND, which will miss sessions that mention only some keywords.
If a broad OR query returns no results, try searching individual keywords in parallel.
```

## Difference from Memory

| Dimension | Memory | Session Search |
|------|--------|----------------|
| **Content** | Stable facts, preferences | Full conversation history |
| **Capacity** | Limited (~3500 characters) | Unlimited (SQLite) |
| **Retrieval** | Auto-injected every turn | Searched on demand |
| **Format** | List of entries | Structured conversation |
| **Use** | Core behavioral guidance | Recalling context |

## Use Cases

```text
When the user says:
- "we did this before" → session_search
- "remember when..." → session_search
- "last time we..." → session_search
- "what did we do about X?" → session_search

When you suspect:
- relevant context exists in a past session → session_search
- don't make the user repeat themselves → session_search
```

## Data Flow

```text
Session ends
  ↓
SessionDB.save_session()
  ↓
Write to SQLite + FTS5 index
  ↓
User initiates a search
  ↓
FTS5 full-text search
  ↓
Dedupe by lineage root + extract message windows and bookends
  ↓
Return real messages (no LLM step)
```

## Session Deletion and Pruning

`delete_session()` and `prune_sessions()` use an **orphan strategy** rather than cascading deletion:

- When deleting a parent session, the child sessions' `parent_session_id` is set to `NULL` (orphaned) rather than deleted along with it
- Child sessions produced by compression splits remain searchable after the parent session is cleaned up
- `prune_sessions(older_than_days=90)` only cleans up ended sessions; active sessions are unaffected

Design intent: protect the integrity of historical data and avoid a cleanup operation accidentally deleting valuable conversation records.

### Automatic Pruning + VACUUM at Startup (v2026.4.18+)

`state.db` previously grew without bound — a heavy user (gateway + cron) reported 384MB / 982 sessions / 68K messages causing performance degradation, dropping to 43MB after a manual `hermes sessions prune --older-than 7` + `VACUUM`. v2026.4.18+ runs this automatically at startup:

```python
# hermes_state.py
class SessionDB:
    def vacuum(self): ...

    def maybe_auto_prune_and_vacuum(
        self,
        retention_days: int = 90,        # clean up ended sessions older than 90 days
        min_interval_hours: int = 24,    # default once per day
        vacuum: bool = True,
    ) -> Dict[str, Any]:
        """Idempotent: the state_meta table records last_auto_prune; a shared lock across
        processes within the same HERMES_HOME
        Returns {'skipped', 'pruned', 'vacuumed', 'error'?}"""
```

- Adds a `state_meta` key/value table to store the last-run timestamp (key: `last_auto_prune`)
- Shared across all Hermes processes under the same `HERMES_HOME`; a no-op within `min_interval_hours`
- **Smart VACUUM**: VACUUM is actually run only when `pruned > 0` (`hermes_state.py:1567`); an empty cleanup does not waste I/O
- Never raises — failures log a warning and do not affect startup

## `/usage` Now Shows Account Limits (v2026.4.18+)

The `/usage` command appends **account-level quota info** (remaining quota, period, and rate limits returned by the provider side) below the existing token table:

- CLI (`cli.py`): fetched within a `concurrent.futures.ThreadPoolExecutor(max_workers=1)` + 10s timeout, so a slow provider does not block the prompt
- Gateway (`gateway/run.py`): fetched via `asyncio.to_thread`; when no agent is resident, the provider is resolved from the persisted `billing_provider` / `billing_base_url` fields
- The new module `agent/account_usage.py` (326 lines) provides two entry points, `fetch_account_usage(provider, base_url, api_key)` and `render_account_usage_lines(snapshot, markdown)`

## v0.15.1 Maintenance-Window Increment (2026-05-31, hermes `eb3cf9750`)

### 1. FTS5 graceful degradation — no longer fails to start when SQLite lacks FTS5 (a cluster of 4 commits)

Four in a row: `5ad2b4c6d` `97ecfa0fc` `a7421dc7d` `355af2c20`:

**Probe point** (`hermes_state.py:452 _sqlite_supports_fts5(cursor)`)

```python
# Actual logic: CREATE VIRTUAL TABLE ... USING fts5(...); on failure → False
```

**Gate point — `_ensure_fts_schema`** (`:514`)

- FTS5 available: create the regular FTS5 table + triggers + the trigram CJK table (`:778 v10`)
- FTS5 unavailable: only log `logger.warning("SQLite FTS5 unavailable for %s; full-text session search disabled. Use a Python whose bundled SQLite ships FTS5 ... rather than a stripped distribution.", db_path)` (`:441-444`), and the **session write path continues** (the FTS5 table does not exist, but message bodies are still INSERTed into the messages table).

**Automatic backfill** (`:525` note + `:797-812`)

- On the first switch to a runtime that **does** have FTS5, `_ensure_fts_schema` retries the CREATE and backfills the existing messages table into the FTS5 index.

**Trigram CJK table gated the same way** (`:774-812`)

- The v10 trigram FTS5 table (used for CJK / substring search, because the unicode61 tokenizer does not tokenize CJK) is likewise gated by the `fts5_available` flag.
- `:812` if any stage of table creation fails, set `fts5_available = False`, ensuring the whole sweep is skipped.

### 2. uv-managed Python ensures FTS5 (`4fa20f9a8`, #?)

`fix(install): ensure the uv-managed Python ships SQLite FTS5`:

- uv's python-build-standalone (PBS) only added FTS5 in mid-2025 (PBS #694).
- An **old interpreter** in uv's local store (a stale version pulled down the last time the user installed uv) may not have FTS5. `uv python find` may hit this stale version.
- Fix: install via `uv python install --force` or pick a newer build, ensuring FTS5 is included.

### 3. `ec67def5b` `fix(install): refresh stale uv so installs actually get FTS5 Python` (#35541)

Like §2 but from the **uv-itself** layer: if the uv binary is old, refresh uv so it can pull down PBS with FTS5.

### 4. `fix(session): point no-FTS5 warning at the supported install` (`a7421dc7d`)

Changes the warning text from "use a Python with FTS5" to specific guidance: "Use `uv tool install hermes-agent --force` to get the supported uv-managed Python with FTS5".

### 5. Mid-session model switch persisted to the DB (`794519c6a` + `e1945ff69`)

`fix(state): persist mid-session model switch to database`:

- After the user switches models via `/model`: the gateway updates the **in-memory** agent + session override, but the **DB is untouched**.
- `update_token_counts()` uses `COALESCE(model, ?)` and only fills NULL, so the dashboard always shows the original model.
- Fix: add `SessionDB.update_session_model(session_id, model)` for an explicit UPDATE.
- `e1945ff69` follow-up tests: assert overwrite rather than fill-NULL-only; the getattr-guard text path (the gateway test constructs a mock gateway with `object.__new__()`, which has no `_session_db` attribute, requiring `getattr(self, '_session_db', None)` to guard against AttributeError).

---

## Related Pages

- [[gateway-session-management]] — gateway session management (SessionStore uses SessionDB)
- [[cli-architecture]] — session management and search commands in the CLI
- [[skills-and-memory-interaction]] — Session Search as the third persistence mechanism

## Related Files

- `hermes_state.py` — SessionDB implementation
- `tools/session_search_tool.py` — Session Search tool
- `agent/trajectory.py` — trajectory-saving helper
