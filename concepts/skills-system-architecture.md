---
title: Skills System Architecture
created: 2026-04-07
updated: 2026-06-01
type: concept
tags: [skill, architecture, module, prompt-builder, curator, bundles, skills-hub-health, blank-slate-skills, curator-inactivity-prune, telemetry-decoupled]
sources: [tools/skills_tool.py, tools/skill_manager_tool.py, tools/skills_hub.py, tools/skills_guard.py, tools/skill_usage.py, tools/skill_provenance.py, run_agent.py, agent/prompt_builder.py, agent/curator.py, agent/curator_backup.py, agent/skill_bundles.py, hermes_cli/curator.py, hermes_cli/skills_hub.py, hermes_cli/plugins.py, agent/skill_utils.py, scripts/build_skills_index.py, scripts/install.sh, tools/skills_sync.py, .github/workflows/skills-index-freshness.yml]
---

> **v2026.5.7 increment**:
>
> - **Curator subcommand expansion**: in addition to `status / run / pause / resume / pin / unpin / restore`, the following were added:
>   - `hermes curator archive <skill>` — immediately archive by hand (`hermes_cli/curator.py:258` `_cmd_archive`)
>   - `hermes curator prune --days N` — bulk-archive items idle for N days (line 295 `_cmd_prune`, default 90 days, pinned are skipped)
>   - `hermes curator list-archived` (#21236)
>   - `hermes curator run` now returns results **synchronously** (no longer polling) (#21216)
> - **Self-improvement loop upgrade** (v2026.4.30): class-first (rubric-based), active-update biased, handles `references/` / `templates/` subfiles, correctly inherits the parent agent's live runtime (provider / model / credentials), and is restricted to the memory + skills toolset.
> - **`[[as_document]]` directive** (#21210) — skill output can add this marker to force the platform to deliver it as a document. Source `gateway/platforms/base.py:1899-1923`.
> - **`/reload-skills`** (v2026.4.23+) — hot reload that does not invalidate the prompt cache (already covered on 04-29).

# Skills System Architecture

## Overview

The Hermes Agent's skills system is a **Progressive Disclosure** architecture, inspired by Anthropic's Claude Skills system. The core idea is: load full instructions only when needed, and otherwise keep only lightweight metadata, to conserve the token budget.

## v0.12.0+ Major Changes

### 1. Background Review v2

`agent/background_review.py` was substantially rewritten in v0.12.0 (PRs #16026 / #17213 / #16099 / #16569 / #16204 / #15057):

- **Rubric-ized** (class-first), no longer free-form.
- **active-update biased**: prefers "the skill just loaded", avoiding drift to unrelated skills.
- Handles the `references/` and `templates/` subfiles.
- **Correctly inherits the parent runtime**: provider / model / credentials actually propagate to the fork.
- **Toolset restricted to memory + skills**, preventing the fork from running off and writing files arbitrarily.
- Clean shutdown of the memory provider.
- Prior-turn tool messages are **not included in the summary**, giving the fork a clean context.

### 2. Curator Upgraded to 1781 Lines

`agent/curator.py` grew from 869 lines to **1781 lines**. The `hermes curator` subcommand family (`hermes_cli/curator.py`):

```
hermes curator status         # sort skills (most-used / least-used)
hermes curator run            # trigger one review immediately, **executes synchronously**, results shown directly
hermes curator pause          # pause inactivity-triggered automatic review
hermes curator resume         # resume
hermes curator pin <skill>    # pin, bypassing automatic conversion
hermes curator unpin <skill>
hermes curator restore <skill> # revive an archived skill
hermes curator list-archived  # view historical archives
hermes curator archive <skill> # archive manually
hermes curator prune          # prune manually
```

- Reports: `logs/curator/<run>/run.json` + `REPORT.md`.
- State classification: `consolidated` (merged into another skill) vs `pruned` (entirely pruned) — determined jointly by model + heuristic.
- Unified in the `auxiliary.curator` config: `hermes model` selects the curator model separately, and the dashboard manages it separately.
- **Always touches only agent-created skills** (`tools/skill_usage.is_agent_created`); bundled / hub-installed skills are doubly filtered and protected.
- **Always archives, never deletes**, recoverable.
- Pinned skills **bypass all automatic conversion**.
- Uses an aux client, **never pollutes the main session's prompt cache**.

### 3. `/reload-skills` — prompt-cache-safe rescan

v0.11.0 introduced `/reload-skills`. The **key design** is: after rescanning `~/.hermes/skills/`, it **does not rebuild the system prompt** — because skills are loaded on demand via `skill_view` and do not reside permanently in the system prompt. So newly installed/uninstalled skills do not invalidate the prompt cache. After the rescan, the agent is notified via a **next-turn note**, with each skill accompanied by a 60-character description.

> Note that early in v0.11.0 there was once a `skills_reload` agent tool, which was removed during a refactor (commit `dd2d1ba5e`) — because it **would** invalidate the prompt cache. The slash command `/reload-skills` does not touch the cache.

### 4. `/reload-mcp` — explicit cache invalidation

MCP tools enter the system prompt, so reloading them invalidates the cache. The CLI pops up a **"don't ask again in the future"** confirmation dialog.

### 5. Pinned Skills Write Protection

`_pinned_guard()` intercepts on the create/update/archive/delete paths of `skill_manage` — a skill pinned by the curator **cannot be changed by any means** (including the agent itself wanting to change it).

### 6. New Built-in Skills

| skill | Source |
|-------|------|
| **ComfyUI v5** (`skills/creative/comfyui/`) | v0.12.0, promoted from optional to bundled, rewritten as official CLI + REST, with a hardware gate for local installation |
| **TouchDesigner-MCP** (`skills/creative/touchdesigner-mcp/`) | v0.12.0 bundled + GLSL / post-FX / audio / geometry + 9 reference docs |
| **Humanizer** | v0.12.0 — strips AI-isms |
| **claude-design** | v0.12.0 — HTML artifact + DESIGN.md Google spec |
| **bundled hermes-achievements** | v0.12.0 plugin, scans the full session history |
| **direct-URL skill install** | v0.12.0 — `skill_manage install_from_url ...` |
| **external_dirs write permission** | v0.12.0 — once configured, `skill_manage` can modify a third-party skill tree |

---

## Core Components

### 1. Tool Layer (`tools/skills_tool.py`)

Provides two tools:
- **`skills_list`** — returns a list of skill metadata (name, description, category), token-efficient
- **`skill_view`** — loads the full skill content (SKILL.md + optional reference files)

### 2. Prompt-Building Layer (`agent/prompt_builder.py`)

On each system prompt build:
- Scans the `~/.hermes/skills/` directory
- Parses the YAML frontmatter of each SKILL.md
- Builds a skill index manifest injected into the system prompt
- Caches the result using [[prompt-builder-architecture]]

### 3. Skill Directory Structure

The structure of a single skill directory:

```
my-skill/
├── SKILL.md              # main instruction file (required)
├── references/           # supporting documents
│   ├── api.md
│   └── examples.md
├── templates/            # output templates
└── assets/               # supplementary files (agentskills.io standard)
```

**Two top-level skill trees in the repo**: in addition to `~/.hermes/skills/` (user/agent skills), the repo itself now has two independent top-level trees:

- **`skills/`** — core skills bundled with the repo
- **`optional-skills/`** — an optional skill tree organized by category, installed by users on demand

New skills added under `optional-skills/` include:

- `optional-skills/research/osint-investigation`
- `optional-skills/research/darwinian-evolver`
- `optional-skills/devops/pinggy-tunnel`
- `optional-skills/blockchain/evm`
- `optional-skills/finance/stocks`
- `optional-skills/creative/hyperframes`
- `optional-skills/software-development/rest-graphql-debug` (the former `api-testing` has been renamed to `rest-graphql-debug`)

### 4. SKILL.md Format

```yaml
---
name: skill-name                    # required, max 64 chars
description: Brief description      # required, max 1024 chars
version: 1.0.0                      # optional
license: MIT                        # optional
platforms: [macos]                  # optional — restrict the OS platform
prerequisites:                      # optional — runtime requirements
  env_vars: [API_KEY]               #   environment variables
  commands: [curl, jq]              #   command checks
setup:                              # optional — interactive setup
  help: "Get key at https://..."    #   help text
  collect_secrets:                  #   secret collection
    - env_var: API_KEY
      prompt: "Enter your API key"
      secret: true
metadata:                           # optional
  hermes:
    tags: [fine-tuning, llm]
    related_skills: [peft, lora]
---

# Skill Title

Full instructions and content here...
```

## Skill Discovery Flow

```python
# 1. Get all skill directories
get_all_skills_dirs() → [Path, Path, ...]

# 2. Parse the frontmatter of each SKILL.md
parse_frontmatter(raw_content) → (dict, body)

# 3. Check platform compatibility
skill_matches_platform(frontmatter) → bool

# 4. Extract conditional activation rules
extract_skill_conditions(frontmatter) → {
    "requires_tools": [...],
    "requires_toolsets": [...],
    "fallback_for_tools": [...],
    "fallback_for_toolsets": [...]
}

# 5. Build the skill index injected into the system prompt
_build_skills_index(available_tools, available_toolsets) → str
```

## Conditional Activation Mechanism

Skills can be displayed conditionally based on the tools/toolsets currently available:

- **`requires_tools`** — displayed only when specific tools are available
- **`requires_toolsets`** — displayed only when specific toolsets are available
- **`fallback_for_tools`** — hidden when the primary tool is available (acts as a fallback)
- **`fallback_for_toolsets`** — hidden when the primary toolset is available

## Platform Filtering

Via the `platforms` frontmatter field (a YAML list, e.g., `platforms: [macos, linux]`), a skill can be restricted to load only on specific OSes:
- `macos` → `sys.platform == "darwin"`
- `linux` → `sys.platform == "linux"`
- `windows` → `sys.platform == "win32"`

The execution logic is in `skill_matches_platform(frontmatter)` at `agent/skill_utils.py:92`: a **field that is empty or missing is treated as compatible with all platforms** (backward compatibility), and `PLATFORM_MAP` maps friendly names to `sys.platform` prefixes. During prompt assembly (`agent/prompt_builder.py:1050`), non-matching skills are filtered out of the system prompt. v2026.5.x backfilled the `platforms` frontmatter for all 79 built-in + 63 optional skills, and gated 7 Linux/macOS-only skills against Windows.

## Plugin-Namespaced Skills (2026-04-14)

In addition to the flat-directory scan of `~/.hermes/skills/`, plugins can also register **namespaced skills**, avoiding name collisions with built-in skills.

### Registration

```python
# A plugin's __init__.py
def register(ctx):
    ctx.register_skill(
        name="deploy",
        path=Path(__file__).parent / "skills" / "deploy" / "SKILL.md",
        description="Deploy a service to production",
    )
```

`PluginContext.register_skill()` internally stores it as a qualified name in `{plugin_name}:{name}` format; for example, the `deploy` skill registered by the plugin `myops` is actually named `myops:deploy`.

**Validation rules** (`hermes_cli/plugins.py:267`):
- `name` cannot contain `:` (the namespace is automatically derived from the plugin name)
- `name` must match `[a-zA-Z0-9_-]+`
- the SKILL.md pointed to by `path` must exist

### Dispatch Logic

`skill_view(name)` at `tools/skills_tool.py:822` detects the `:` separator:
- **a name with `:`** → `parse_qualified_name(name)` → routes to `_serve_plugin_skill(namespace, bare)`
- **a bare name** → continues through the existing flat-tree scan of `~/.hermes/skills/`

When a plugin skill is loaded, the full set of guards runs:
1. The plugin is disabled → returns an error (with a `hermes plugins enable` hint)
2. The platform doesn't match (`skill_matches_platform`) → returns UNSUPPORTED
3. Injection-pattern scan (`_INJECTION_PATTERNS`) → logged but still loaded (consistent with local skills)
4. On return, it attaches a **bundle context banner** listing the plugin's other skills for the agent's reference

### Not in the System Prompt Index

**Key difference**: plugin skills **do not appear** in the system prompt's `<available_skills>` manifest; they are **explicitly opt-in** — the agent must know the name (via documentation or the plugin README) to call `skill_view("myops:deploy")`.

Reasons for this design:
- Avoid plugins polluting the main prompt (the system prompt is already large)
- Avoid the prefix cache being invalidated by fluctuations in the number of third-party plugins
- Whatever plugins the user installs, the agent should not automatically be aware of all of them

### Related APIs

| Symbol | Location | Purpose |
|---|---|---|
| `PluginContext.register_skill()` | `hermes_cli/plugins.py:267` | Plugin registration entry point |
| `PluginManager._plugin_skills` | `hermes_cli/plugins.py` | Registry storage |
| `parse_qualified_name()` | `agent/skill_utils.py:451` | Decomposes `ns:bare` |
| `is_valid_namespace()` | `agent/skill_utils.py` | Namespace validity check |
| `_serve_plugin_skill()` | `tools/skills_tool.py:718` | Load + guard + banner |
| `_INJECTION_PATTERNS` | `tools/skills_tool.py` (module level) | Injection detection shared with local skills

## Secret Management

A skill can declare the environment variables it requires, and the system will:
1. Check whether `~/.hermes/.env` already sets them
2. If missing and in CLI mode, collect interactively via a callback
3. In Gateway mode, prompt the user to configure manually
4. Persist to the `.env` file after saving

## Automatic Skill Review (Background Review)

Hermes doesn't just use skills passively; it can also **autonomously create and update skills**. This is Hermes's "self-evolution" mechanism.

### Trigger Conditions

Triggered when three conditions are simultaneously satisfied:

```python
if (self._skill_nudge_interval > 0                          # feature not disabled
        and self._iters_since_skill >= self._skill_nudge_interval  # cumulative tool calls reached the threshold
        and "skill_manage" in self.valid_tool_names):        # the skill_manage tool is available
```

```yaml
# config.yaml
skills:
  creation_nudge_interval: 15   # trigger one review every 15 cumulative tool calls (0 = disabled)
```

Note: the counter accumulates the **number of tool-loop iterations** (not conversation turns), and keeps accumulating across turns. When the agent proactively calls `skill_manage`, the counter resets to zero.

### Execution Flow

```text
cumulative tool calls reach 15
    ↓
after the turn ends, spawn a background agent (separate thread, max_iterations=8)
    ↓
the background agent gets the full conversation snapshot and reviews:
  "Is there any non-trivial experience that went through trial-and-error, a change of direction, or where the user expected a different approach?"
    ↓
three outcomes:
  ├── there's an existing skill → call skill_manage to update
  ├── there isn't, but it's worth creating → call skill_manage to create
  └── nothing worth saving → "Nothing to save." and end
    ↓
terminal prints: 💾 Skill "docker-network-debug" created
```

### Design Characteristics

- **Doesn't block the user**: starts only after replying to the user, so it doesn't add conversational latency
- **Doesn't modify the main conversation**: the background agent runs independently and doesn't affect the main agent's message history
- **Shares the memory store**: the background agent shares `_memory_store` with the main agent, so skill writes are immediately available
- **Can be merged with the Memory Nudge**: when skill review and memory review trigger at the same time, a merged prompt handles both in one go

### Difference from Manual Creation

| | Manual creation (user instruction) | Automatic creation (Background Review) |
|---|---|---|
| Trigger method | The user says "help me create a skill" | The system counter triggers automatically |
| Content source | Specified by the user | The background agent distills it from the conversation |
| Quality | Controlled by the user | The agent decides on its own, and may create or skip |
| LLM consumption | Part of the main conversation | Additional consumption (the background agent runs at most 8 iterations) |

## Curator — Autonomous Skill Maintenance (introduced in v2026.4.23, fully refactored to 1781 lines in v0.12+)

`agent/curator.py` (1781 lines) + `agent/curator_backup.py` + `hermes_cli/curator.py` (582 lines). It evolved from "passively cleaning up expired skills" to **active umbrella consolidation + a multi-layer safety net (backup / pin / dry-run) + unified aux model routing**.

### Invariants (load-bearing invariants)

- **Never touch** bundled or hub-installed skills (`.bundled_manifest` + `.hub/lock.json` double filter, `tools/skill_usage.py:159-217`)
- **Never auto-delete** — only archive (`.archive/` subdirectory), recoverable via `hermes curator restore <skill>`
- **Pinned skills skip all automatic conversion**: `tools/skill_manager_tool.py:_pinned_guard()` intercepts on the `skill_manage` write path
- Uses an aux client, **never pollutes the main session's prompt cache**
- Takes an **automatic tarball snapshot** to `~/.hermes/skills/.curator_backups/{TS}/` before running, recoverable via `hermes curator rollback`

### Unified auxiliary.curator Config (v0.12, `agent/curator.py:1557-1620`)

```yaml
auxiliary:
  curator:
    provider: openrouter
    model: anthropic/claude-haiku-4-5
    api_key: ...
    base_url: ...
    timeout: 300
```

- Primary path: `auxiliary.curator.*`
- Compatibility fallback: `curator.auxiliary.{provider,model}` (with a deprecation warning)
- Neither configured → fall through to the main chat model
- Fully integrated with the `hermes model` CLI + the dashboard Models tab

### Consolidated vs Pruned Classification (v0.12, `agent/curator.py:498-611, 1021-1049`)

The report explicitly distinguishes two kinds of archiving:

| Type | Meaning |
|------|------|
| **Consolidated** | The content was merged into an umbrella skill; archived but the content is retained |
| **Pruned** | Purely expired, with no target umbrella; archived directly |

Three-step heuristic classification:

1. Parse the model's structured YAML block (`consolidations:` / `prunings:` + rationale)
2. Tool-call heuristic (detect `write_file`/`patch`/`create` references to deleted skills)
3. Reconcile: the model provides intent, the heuristic verifies it (umbrella exists + content retained)

`_extract_absorbed_into_declarations()` reads the `absorbed_into` parameter ground truth on the `skill_manage` delete call.

### Triggering and Execution

Enabled by default, **inactivity-triggered** (no cron daemon): checked at CLI / Gateway startup:

1. Last run > `interval_hours` (default `DEFAULT_INTERVAL_HOURS = 24 * 7`, i.e., 7 days, `agent/curator.py:56`)
2. Agent idle > `min_idle_hours` (default `DEFAULT_MIN_IDLE_HOURS = 2`, `agent/curator.py:57`)
3. State-machine thresholds: `DEFAULT_STALE_AFTER_DAYS = 30` (line 58) / `DEFAULT_ARCHIVE_AFTER_DAYS = 90` (line 59)

The Gateway also hooks into the cron-ticker for periodic checks.

### State Machine (pure auto, no LLM)

```
active ──≥ stale_after_days (default 30)─→ stale ──≥ archive_after_days (default 90)─→ archived
   ↑                                                                              │
   └────────────────── used again ───────────────────────────────────────────────────┘
```

The transitions are in `agent/curator.py:256-296`. Pinned skills always skip automatic conversion.

### Umbrella-Building Prompt (v0.12, `agent/curator.py:330-445`)

Instructions for the LLM review pass:

- **Goal**: build class-level umbrellas, prohibiting "one bug, one skill" fragmentation
- **Strategy**: scan PREFIX CLUSTERs (skills with the same first word / same domain) → merge into an umbrella / create a new umbrella + archive siblings / demote to support files (references/templates/scripts)
- **Structured output (required)**:

```yaml
consolidations:
  - from: <old-skill>
    into: <umbrella>
    reason: <one sentence>
prunings:
  - name: <skill>
    reason: <one sentence>
```

- **Hard rules**: bundled/hub cannot be deleted, pinned cannot be touched, archives only, **merge based on CONTENT** (not use_count)

### Per-run Report (v0.12, `agent/curator.py:452-471, 970-1070`)

Each run writes `~/.hermes/logs/curator/{YYYYMMDD-HHMMSS}/`:

- `run.json` — machine-readable (before/after counts, state transitions, tool calls, classification)
- `REPORT.md` — human-readable narrative (auto-transitions, LLM review summary, consolidated → umbrella map, pruned + stale timestamps)

`state.last_report_path` points to the latest report, and `hermes curator status` displays the path directly.

### Sidecar telemetry (`tools/skill_usage.py:1-150`)

Each skill maintains a `.usage.json` sidecar:

- **Counters**: `use_count` / `view_count` / `patch_count`
- **Timestamps**: `last_used_at` / `last_viewed_at` / `last_patched_at` / `created_at` / `archived_at`
- **Lifecycle**: active / stale / archived (orthogonal to pinned)
- **Derived**: `latest_activity_at()` takes the most recent (**deliberately excludes creation**), `activity_count` accumulates
- **Atomic write**: tempfile + `os.replace`; all bumps are best-effort and never break the underlying tool

`bump_use()` triggers in three places — `skill_view` / preload / skill invocation (`#17932`) — driving the state machine.

### Provenance (`tools/skill_provenance.py:1-79`)

- `get_current_write_origin()` returns `"background_review"` (curator fork) or `"foreground"` (user-initiated agent)
- `skill_manage(action="create")` automatically calls `mark_agent_created()`, setting `created_by: "agent"`
- The Curator **touches only agent-created skills**, never user-handwritten or hub-installed ones

### Dry-run (v0.12, `agent/curator.py:303-327, 1386-1405`)

```bash
hermes curator run --dry-run
```

Skips automatic conversion, adds `CURATOR_DRY_RUN_BANNER` for the LLM, and the LLM is instructed to "describe what it would do, but not do it." The report is still written, `state.last_report_path` is updated, and `run_count` is not incremented. The user reads it and decides whether to commit.

### Backup / Rollback (v0.12, `agent/curator_backup.py`)

- A tarball is automatically taken before every non-dry-run
- Contains: all SKILL.md + directories / `.usage.json` / `.archive/` / `.bundled_manifest` / `.curator_state` / a cron-jobs.json snapshot (only the skill-referencing part)
- Excludes: `.curator_backups/` itself, `.hub/` (keeps the hub pristine)
- Location: `~/.hermes/skills/.curator_backups/{YYYYMMDD-HHMMSS-NN}/{tar.gz, manifest.json}`
- `hermes curator rollback [--id <stamp>] [-y]` restores the skills tree + skill references in cron (other cron fields untouched)
- Rollback is **itself reversible**: a pre-rollback snapshot is taken before running

### Full CLI Suite (`hermes_cli/curator.py:39-582`)

```bash
hermes curator status                              # health + config + state distribution + pinned + most-active/least-used
hermes curator run [--sync|--background] [--dry-run]
hermes curator pause / resume
hermes curator pin <skill> / unpin <skill>
hermes curator archive <skill> [--reason ...]
hermes curator restore <skill>                     # restore from .archive/
hermes curator list-archived
hermes curator prune [--days N] [--dry-run] [-y]  # bulk-archive by age, default 90d
hermes curator backup [--reason ...]               # manual snapshot
hermes curator rollback [--list|--id <stamp>] [-y]
```

The `/curator` slash command exposes the same-named subcommands.

## Skill Bundles (v0.14, `agent/skill_bundles.py`)

YAML files in `~/.hermes/skill-bundles/` define a bundle: one `/<alias>` loads multiple skills in a single shot.

- Slash dispatch checks bundles first (a bundle wins on name collision, `agent/skill_bundles.py:29-31`)
- `build_bundle_invocation_message()` packs all referenced skills into one message + a bundle header (line 253-340)
- Missing skills are gracefully skipped + a note (line 292-295)
- Each invoked skill gets `bump_use()` (line 299-302)

**`/reload-skills`**: rescans `~/.hermes/skills/` to discover newly installed/uninstalled skills, with no need to restart the process. **A user-initiated rescan** — it does not reset the prompt cache (skills are invoked on demand via `/skill-name`, `skills_list`, `skill_view`, and don't need to reside in the system prompt). After the rescan, the agent is notified via a next-turn note, with each added/removed skill accompanied by a 60-character description.

> Note: the original PR included a `skills_reload` agent tool, but it was explicitly removed in a subsequent refactor (`dd2d1ba5e`) — the agent can already see newly installed skills on disk via `skill_view` / `skills_list`, so no extra schema surface is needed.

**`/reload-mcp` adds a confirmation prompt**: an MCP reload invalidates the prompt cache, so the gateway now pops up a confirmation dialog (including a "don't ask again in the future" opt-out option) to avoid mistakenly clearing the expensive cache.

## Deletion Protection for Pinned Skills (v2026.4.23+, narrowed after #20220)

`_pinned_guard(name)` at `tools/skill_manager_tool.py:137` checks the pinned status on the `skill_manage` write path.

**Originally** (`#17562`), pin was a "hard fence" that intercepted all of `skill_manage`'s write actions (edit, patch, write_file, remove_file, delete). But `#20220` **narrowed it to intercept only `delete`**:

```python
# tools/skill_manager_tool.py:_pinned_guard
if rec.get("pinned"):
    return (
        f"Skill '{name}' is pinned and cannot be deleted by "
        f"skill_manage. Patches and edits are allowed on pinned skills; "
        f"only deletion is blocked. Run `hermes curator unpin {name}` first."
    )
```

Reason for narrowing: pin conflated two concerns — "deletion protection" (don't let the curator archive or the agent delete a stable skill) and "content freeze" (don't let the agent rewrite it midway). In practice, users pin for the former; the latter created the friction of "unpin → patch → re-pin", which instead let pinned skills gradually go stale.

So now:

- **`skill_manage(action='delete')`** — pinned skills are rejected.
- **edit / patch / write_file / remove_file** — pinned skills **are allowed through**, and the agent can still keep improving them.
- **the curator itself** — still completely avoids pinned skills (both automatic archiving and the LLM review skip them, `agent/curator.py`).
- **`hermes curator archive <skill>`** — this is a deletion-equivalent archiving action; on a pinned skill it still rejects.

To completely delete a pinned skill, you must first run `hermes curator unpin <name>`.

## Skills Hub — Sources and Trust (v2026.5.x)

`tools/skills_hub.py` installs skills from a variety of sources.

**Trusted "tap" mechanism**: `GitHubSource.DEFAULT_TAPS` is the built-in list of taps, and v2026.5.x adds `huggingface/skills` (alongside `openai/skills`, `anthropics/skills`, `VoltAgent/awesome-agent-skills`). User taps are managed by `TapsManager` and stored in `~/.hermes/.hub/taps.json`. Trust levels are `builtin` / `trusted` / `community` — `trust_level_for()` returns `trusted` only for repos within `TRUSTED_REPOS`.

**Direct HTTP(S) URL install**: `UrlSource(SkillSource)` (`skills_hub.py:978`) — the identifier is just the URL, it claims bare HTTP(S) URLs ending in `.md`, supports only a single-file SKILL.md, has a trust level that is always `community`, and runs the security scan like any other source.

## Skills Hub & Default taps (v0.14)

`tools/skills_hub.py:330-337` default taps:

```python
DEFAULT_TAPS = [
    {"repo": "openai/skills", "path": "skills/"},
    {"repo": "anthropics/skills", "path": "skills/"},
    {"repo": "huggingface/skills", "path": "skills/"},      # added trusted in v0.14
    {"repo": "VoltAgent/awesome-agent-skills", "path": "skills/"},
]
```

`huggingface/skills` enjoys the **trusted** trust level (installs once caution validation passes).

**Direct-URL install** (`tools/skills_hub.py:397+`):
```bash
skills_hub install <github-raw-url>
```
Downloads from any GitHub repo + a skills_guard scan.

**External dirs** (`agent/skill_utils.py:242-282`):
```yaml
skills:
  external_dirs:
    - /path/to/team-skills
    - ~/.agents/skills
```
Scanned in parallel with `~/.hermes/skills/`.

## Skills Guard — Security Scanning (`tools/skills_guard.py:1-933`)

Runs on every hub install:

- **Trust level**: builtin (never scanned) / trusted (openai/anthropics/huggingface/skills) / community (others)
- **Install policy** (`tools/skills_guard.py:41-51`): safe is always allowed; caution depends on trust (trusted is let through, community is blocked); dangerous is always blocked (agent-created prompts for confirmation)
- **~56 threat patterns** (`tools/skills_guard.py:86-488`): exfil (env vars / SSH/AWS dirs / base64+env), injection (jailbreak / role-hijack / system prompt leak), destructive (rm -rf / mkfs / dd), persistence (cron / `~/.bashrc` / sudoers), network (reverse shell / tunnel), obfuscation (eval / base64 pipe), supply chain (unpinned dep / remote fetch), privilege escalation (sudo / setuid), agent config tampering
- **Structural checks** (`tools/skills_guard.py:738-852`): file count, total size, binaries, symlink escape, executable bits
- **Invisible unicode detection** (`tools/skills_guard.py:581-594`): zero-width joiners, directional overrides, BOMs used for injection
- **Content hash**: SHA-256 of the skill directory, for integrity tracking

## AST Deep Diagnostics (2026-05-23, `tools/skills_ast_audit.py:84`)

`hermes skills audit [name] --deep` and `hermes skills inspect <identifier>` trigger `ast_scan_path(path)` (`hermes_cli/main.py:12324-12333` flag definition; `hermes_cli/skills_hub.py:938-950` integration) — adding, on top of the Skills Guard regex, a layer of **AST-level dynamic-construction recognition**:

- `importlib.import_module(computed)` / `__import__(computed)`
- `getattr(obj, computed)` / `obj.__dict__[computed]`
- Other import / attribute access that bypasses static regex via runtime string concatenation

The output is labeled as **"diagnostic hints"**, not a "security verdict":

| File | Line | pattern_id | Description |
|------|----|-----------|------|
| ... | ... | ... | ... |

**Relationship to Skills Guard**:

- `tools/skills_guard.py` is the **install gate** (block / allow / confirm).
- `tools/skills_ast_audit.py` is a **review aid** (assists during manual review, does not affect install decisions) — `--deep` is opt-in and not enabled by default.

Design trade-off (`7255050 feat` → `4254f7d refactor` cut 600 lines within a single day): the original PR used a dataclass + a severity field + three entry points; the refactor merged it into a single `ast_scan_path(path)` + a `(file, line, pattern_id, description)` tuple, removing severity (which overlapped with the install gate's responsibility).

## Skills Hub Health Monitoring (2026-05-26 NEW, feat #32345)

`d8703e27f feat(skills-hub): health checks, freshness badge, and a watchdog cron` + `cea87d913 fix(skills-hub): show every catalog source` introduce a **three-layer silent-rot guard** — to quote the commit body: "a silent regression like 'OpenAI tap moved its skills' now fails the build instead of shipping a quietly broken catalog".

### Build-time Health Floors — `scripts/build_skills_index.py:330-348`

```python
EXPECTED_FLOORS = {
    "skills.sh":  100,
    "lobehub":    100,
    "clawhub":     50,
    "official":    50,
    "github":      30,    # collapsed across all GitHub taps
    "browse-sh":   50,
}

MIN_TOTAL = 1500
```

If any source has `count < floor`, or the total is `< MIN_TOTAL` → `sys.exit(2)`, and the CI workflow fails loud. The failure copy makes it explicit: if a source really went offline, the floor must be lowered in **the same PR**, to avoid silently accepting a degraded catalog.

`skills-sh` and `skills.sh` are two labels for the same source, and their counts are merged (line 343-345).

### Page-level Freshness Signal

`website/scripts/extract-skills.py` synchronously generates `website/src/data/skills-meta.json`, containing a `generated_at` ISO timestamp + the current count for each source. `website/src/pages/skills/index.tsx` renders "Catalog refreshed N hours ago · auto-rebuilt twice daily" beneath the hero copy. If the cron stops → users immediately see the staleness without going through the issue-feedback chain.

### Watchdog Cron — `.github/workflows/skills-index-freshness.yml` (149 lines)

Pulls the live `/docs/api/skills-index.json` every 4 hours:

- Validates shape + age (>26h counts as stale) + the same per-source floors
- If any item is wrong → opens an issue (or appends a comment to an existing issue prefixed `[skills-index-watchdog]`, to avoid duplicate issue spam)
- Live probe confirmation: `total=2456, all 6 sources above floor, age 0.1h → issues=NONE` (commit body)

### Catalog Source Full-display Fix (`cea87d913`)

Previously the React page only displayed some sources (the chunked rendering logic missed a source mapping); now all 6 sources, including `skills.sh / ClawHub / browse.sh / OpenAI`, are included in the page facets. Affects `website/scripts/extract-skills.py` +229 / `website/scripts/prebuild.mjs` +71 / `website/src/pages/skills/index.tsx` +93.

## Skill Install Rejects Symlinks (2026-05-26 NEW, fix)

`tools/skills_hub.py:3046-3058` (commit `c26af4681`): `install_from_quarantine()` scans the entire quarantined skill bundle with `quarantine_path.rglob("*")` + `_is_path_redirect(entry)` (line 153-159, including Windows directory junction `is_junction()`) **before** `shutil.move(quarantine_path, install_dir)`. Any symlink/junction entry triggers:

```python
raise ValueError(
    f"Installed skill contains symlinks, which is not allowed: {rel}"
)
```

Threat model (quoting the comment): a malicious skill bundle may contain a symlink pointing outside the skill tree; its target's content would be copied as a regular file into `skills/` by `shutil.move`, and leaked to the agent on the next `skill_view`. This commit completes the v0.14 security wave 3 "6-site symlink rejection matrix" on the **skill-install path**. The old structural check in `tools/skills_guard.py:738-852` only did "symlink escape" (target points outside quarantine) — it is now upgraded to **reject any symlink at all**, because skill view reads directly by path, so the very existence of a symlink is ambiguous. +47 lines of tests.

## New Optional Skills (2026-05-26)

| Path | Description | Status |
|------|------|------|
| `optional-skills/security/web-pentest/SKILL.md` | Authorized web application penetration testing, the Shannon "No Exploit, No Report" methodology + scope/authorization/aux-client leak guardrails | feat #32265 |
| `optional-skills/autonomous-ai-agents/openhands/SKILL.md` | Delegate coding to the OpenHands CLI (model-agnostic via LiteLLM). A model-agnostic option within the `claude-code` / `codex` / `opencode` family | feat closes #477 |
| `optional-skills/software-development/code-wiki/SKILL.md` + 4 templates | Generate a codebase wiki (overview + Mermaid flowchart + per-module deep-dive + class/sequence diagrams + getting-started + API ref); output defaults to `~/.hermes/wikis/<repo>/` | feat closes #486 |

Design principle: all three belong under `optional-skills/` ("when in doubt, optional"), install-on-demand rather than loaded by default. `openhands`'s SKILL.md was rewritten after a verified install (`uv tool install openhands --python 3.12`), because the original PR's SKILL.md was drafted by the OpenHands agent itself and hallucinated non-existent flags such as `--model` / `--max-iterations` / `--workspace` / `--sandbox docker`.

## BrowseShSource — The 8th catalog source (2026-05-27 NEW)

`tools/skills_hub.py:2429 BrowseShSource(SkillSource)` (commit `57145ca`):

- **Source**: [browse.sh](https://browse.sh) — a directory of **200+ site-specific browser-automation SKILL.md** files maintained by Browserbase (Airbnb / Amazon / arXiv / Discord / GitHub / Linkedin / Notion / Stripe ...)
- **API**:
  - directory listing `https://browse.sh/api/skills`
  - single skill detail `https://browse.sh/api/skills/{slug}` returns the `skillMdUrl` CDN URL
- **Design trade-off**: the catalog's `sourceUrl` is a GitHub HTML URL, but the underlying repo is not necessarily public, so it **does not rely** on it for content fetching
- **trust level**: `community` (like other sources not maintained by NousResearch)
- **source_id**: `browse-sh`
- Already incorporated into the catalog source tables at `scripts/build_skills_index.py:264,297` + `hermes_cli/main.py:12451`, with `EXPECTED_FLOORS = 50` (`scripts/build_skills_index.py:336`)

Together with the existing 7 (GitHub / WellKnown / Url / SkillsSh / ClawHub / ClaudeMarketplace / LobeHub), this makes **8 catalog sources** integrated into the Skills Hub.

## Skills Fix Cluster (2026-05-27 NEW)

| Commit | Fix |
|--------|------|
| `0537e26` | **fix(skills): atomic lock write + drop dead `_validate_category_name`** — prevents a lock-file race from leaving a half-finished artifact |
| `ee80dfd` | **fix: preserve skill packages during curator consolidation** — the curator no longer mistakenly deletes a package skill during consolidation |
| `f040710` | **fix: backfill official optional skill provenance** — official optional skills installed by older versions get their provenance backfilled under the new manifest |
| `a38e283` | **fix: preserve nested official skill install paths** — nested install paths are preserved after consolidation |
| `58591d9` | **feat: show names of user-modified skills in bundled skill sync summary** — the sync summary highlights skills the user has modified |
| `7255050` | **feat(skills): add opt-in AST deep diagnostics** — the `audit --deep` / `inspect` subcommands enable the AST deep scan |
| `291a158` | **fix(skills): move `platforms` key out of folded `description: >` scalars** — the YAML folded syntax caused `platforms` to be mis-parsed as part of the description (Windows platform filtering ran empty) |

### 7 Linux/macOS-only Skills Gated on Windows

`b18b17f` "feat(skills): gate 7 Linux/macOS-only skills from Windows via platforms frontmatter" + `98db898` / `db22efb` (79 built-in + 63 optional skills declare platforms) — Windows users no longer mistakenly install skills that won't run.

## 2026-06-01 Increment (hermes `b9646276f`)

### Blank-slate Skills — A Fully Bare Install Path (#36228, `2ed96372a`)

Provides a "bare install" path for users who don't want to be affected by the default bundled skills:

**install-time opt-out**:
- `scripts/install.sh +34/-3` adds the `--no-skills` flag.
- `hermes_cli/main.py +37` `hermes profile create --no-skills` writes a marker (for naming the profile).
- The on-disk marker **file is named `.no-bundled-skills`** (the commit body corrected the `.no-skills` mistake in the docs).

**runtime opt-out / opt-in** (`hermes_cli/skills_hub.py +108`):

```
1075 def do_opt_out(remove: bool = False, ...)
1087     set_bundled_skills_opt_out,
1094     res = set_bundled_skills_opt_out(True)
1145 def do_opt_in(sync: bool = False, ...)
1153     from tools.skills_sync import set_bundled_skills_opt_out, sync_skills
1157     res = set_bundled_skills_opt_out(False)
1550 elif action == "opt-out":
1553 elif action == "opt-in":
1580 _console.print("Usage: hermes skills [browse|search|install|inspect|list|check|update|audit|uninstall|reset|opt-out|opt-in|publish|snapshot|tap]\n")
```

**sync layer** (`tools/skills_sync.py +148`):

- `:43-44` comment _"Marker file written by `hermes profile create --no-skills` (named profiles) and by the installer's `--no-skills` flag (the default ~/.hermes profile)."_
- `:464` empty-result shape `skipped_opt_out: True` lets the caller report "opted out"
- `:753 def set_bundled_skills_opt_out(enabled: bool) -> dict` — the on-disk-state entry point, docstring: _"This is the on-disk-state half of `hermes skills opt-out` / `opt-in`"_

**Key invariant**: **Hub-installed skills are never affected by opt-out** (consistent with the inactivity-pruning behavior below).

### Curator — Inactivity Pruning of Built-in Skills (#36701, `70e1571d8`)

`agent/curator.py +53` + `hermes_cli/config.py +11`: previously the curator only archived/pruned "agent-created skills", and built-in/optional skills were not pruned even after long disuse. Now a curation flag is added (**off by default**):

- Built-in/optional skills whose cumulative `unused_since` exceeds the threshold are soft-archived (stopping the token cost).
- The threshold is **days-since-last-use, counting forward from enablement time** — turning the switch on does **not** mass-prune skills that were historically never used.
- **Hub-installed skills are never pruned** (regardless of the flag state).
- Restoring a built-in clears its suppression.

### Skill Usage Telemetry Decoupled from curation-eligibility (#36701, same commit)

`tools/skill_usage.py +326`. Previously telemetry (view / use / patch counts) was incorrectly gated behind curation-eligibility: built-in skills were tracked only when prunable, and hub skills were never tracked. The fix:

- **Every skill accrues usage counts regardless of provenance** — observability ≠ lifecycle.
- Lifecycle mutators (`set_state` / `set_pinned` / `mark_agent_created`) remain curation-gated.
- New APIs:
  - `usage_report()` — exposes the usage counts of all skills.
  - `provenance()` — exposes the agent / bundled / hub labels.

Companion changes: `agent/curator_backup.py +2`, `tools/skills_sync.py +40`, `tests/agent/test_curator.py +125`, `tests/tools/test_skill_usage.py +116`.

### Skills Guard — `.skillignore` / `.clawhubignore` honeypot (`ba6ffd4ff`)

`tools/skills_guard.py +137`, quoting the commit body:

> _"scan_skill() now honors a skill-provided `.skillignore` / `.clawhubignore` (gitignore-style) so dev/docs artifacts shipped in a skill root are excluded from both structural checks and pattern scanning. SKILL.md is never ignorable."_

- gitignore-style rules exclude dev / docs / temporary files.
- **`SKILL.md` is never ignorable** (prevents a malicious skill from hiding the manifest in the ignore file).
- Previously skills-guard would flag some benign markdown / config as attack patterns; now 80 tests pass (64 old + 16 new).

[[2026-06-01-update#4-curator-built-in-修剪--全-skill-用量遥测]] / [[2026-06-01-update#5-skills-空白起步]] / [[2026-06-01-update#11-skills-guard-良性内容]].

---

## Related Pages

- [[prompt-builder-architecture]] — Skill index construction and conditional activation
- [[skills-and-memory-interaction]] — The interaction design between skills and memory
- [[security-defense-system]] — Skill security scanning and trust-level strategy
- [[kanban-multi-agent-board]] — Coordinating skill distribution during multi-agent collaboration

## Related Files

- `tools/skills_tool.py` — Skill tool implementation
- `agent/prompt_builder.py` — Prompt building and the skill index
- `agent/skill_utils.py` — Skill parsing helper functions
- `agent/skill_commands.py` — Skill slash commands
- `tools/skills_sync.py` — Skill sync mechanism
- `tools/skills_hub.py` — Skills Hub (search/install), `DEFAULT_TAPS` includes huggingface/skills
- `tools/skills_guard.py` — Skill security scanning and trust levels, `TRUSTED_REPOS` includes huggingface/skills
- `tools/skill_manager_tool.py` — Skill management tool, `_pinned_guard()` intercepts delete only
- `agent/curator.py` — Background skill maintenance (state machine, archive classification)
- `hermes_cli/curator.py` — `hermes curator` CLI (status/archive/prune/restore and other subcommands)
- `tools/skill_usage.py` — Skill usage sidecar telemetry (`.usage.json`)
- `scripts/build_skills_index.py:330-348` — **NEW 2026-05-26** Skills Hub `EXPECTED_FLOORS` health floors + `MIN_TOTAL=1500`
- `.github/workflows/skills-index-freshness.yml` — **NEW 2026-05-26** Skills Hub watchdog cron every 4h (149 lines)
- `website/src/data/skills-meta.json` — **NEW 2026-05-26** Freshness metadata (`generated_at` + per-source counts)
- `tools/skills_hub.py:3046-3058` — **NEW 2026-05-26** install_from_quarantine rejects symlinks
- `optional-skills/security/web-pentest/SKILL.md` — **NEW 2026-05-26** Web penetration testing skill
- `optional-skills/autonomous-ai-agents/openhands/SKILL.md` — **NEW 2026-05-26** OpenHands CLI delegation skill
- `optional-skills/software-development/code-wiki/SKILL.md` — **NEW 2026-05-26** Code wiki generation skill
- `tools/skills_hub.py:2429 BrowseShSource` — **NEW 2026-05-27** browse.sh, the 8th catalog source (Browserbase 200+ site-specific browser-automation SKILL.md)
- `scripts/install.sh` — **NEW 2026-06-01** `--no-skills` flag (blank-slate install)
- `hermes_cli/skills_hub.py:1075,1145,1550-1553` — **NEW 2026-06-01** `do_opt_out`/`do_opt_in` + `opt-out`/`opt-in` action routing
- `tools/skills_sync.py:43,464,753` — **NEW 2026-06-01** `.no-bundled-skills` marker + `set_bundled_skills_opt_out(enabled)` on-disk-state entry point
- `tools/skill_usage.py:326` — **NEW 2026-06-01** all-skill telemetry + `usage_report()` + `provenance()` (decouples curation-eligibility; hub is now counted too)
- `agent/curator.py:53` — **NEW 2026-06-01** inactivity pruning of built-ins (off by default + days-since-last-use forward from enablement + hub never pruned)
- `tools/skills_guard.py +137` — **NEW 2026-06-01** `.skillignore`/`.clawhubignore` gitignore-style honeypot (`SKILL.md` is never ignorable)
