---
title: Prompt Builder System Prompt Construction Architecture
created: 2026-04-08
updated: 2026-05-31
type: concept
tags: [architecture, module, component, agent, prompt-builder, promptware-defense, prompt-size-diagnostic]
sources: [agent/prompt_builder.py, agent/system_prompt.py, tools/threat_patterns.py, hermes_cli/prompt_size.py]
---

# Prompt Builder — System Prompt Construction Architecture

## Overview

The Prompt Builder lives in `agent/prompt_builder.py` (about 1456 lines) and provides **component builders for the system prompt**—identity definition, platform hints, skills index, context files, environment hints. All functions are stateless.

The actual **assembly orchestration layer** is `agent/system_prompt.py` (333 lines): `AIAgent._build_system_prompt()` is now just a forwarder that delegates to `build_system_prompt()` in `system_prompt.py`, which is the real orchestrator. It calls the individual component builders of prompt_builder (`build_skills_system_prompt`, `build_context_files_prompt`, `build_environment_hints`, `PLATFORM_HINTS`, etc.) and concatenates the results. `prompt_builder.py` itself no longer handles overall concatenation; it only provides individual components.

Core philosophy: **the system prompt is assembled modularly, and each component can be independently tested and replaced.**

## Architecture Principles

### Prompt Component Hierarchy (Measured Structure)

The `build_system_prompt_parts()` function of `system_prompt.py` produces a **three-layer dict** (`stable` / `context` / `volatile`), and `build_system_prompt()` joins them into a complete system prompt with `"\n\n"`. The real structure has been verified against actual API request captures (about 36K chars / 10K tokens):

```
System prompt = stable + context + volatile (joined with "\n\n")

stable (the stable layer, unchanged within a session, maximizes prefix cache) =
  ① Agent identity — SOUL.md (~/.hermes/SOUL.md, used if it exists, otherwise DEFAULT_AGENT_IDENTITY)
  ② Tool-use enforcement (TOOL_USE_ENFORCEMENT_GUIDANCE, filtered by model family)
  ③ Model-specific execution guidance (OpenAI/Google etc.-specific, filtered by model family)
  ④ Skills index (build_skills_system_prompt, scans ~/.hermes/skills/)
  ⑤ Environment hints (build_environment_hints)
  ⑥ Platform hints (PLATFORM_HINTS, Telegram/Discord/CLI etc.)

context (the context layer) =
  ⑦ User/Gateway system message (if run_conversation passes in system_message)
  ⑧ Project context files (.hermes.md → AGENTS.md → CLAUDE.md → .cursorrules, first match wins)

volatile (the volatile layer) =
  ⑨ Memory guidance + MEMORY snapshot (~/.hermes/memories/MEMORY.md, frozen)
  ⑩ USER PROFILE snapshot (~/.hermes/memories/USER.md, frozen)
  ⑪ External Memory Provider block (mem0/honcho/holographic etc., if enabled)
  ⑫ Session metadata (timestamp, Model, Provider, Session ID)
```

**Key points**:
- **SOUL.md is loaded independently** and does not compete in the first-match-wins selection of "project context files"
- **Memory snapshots use frozen mode**—the system prompt is built only once per session and cached (`self._cached_system_prompt`); it is rebuilt only after context compression, protecting the prefix cache
- **The entire system prompt is a single message** (`role: "system"`), not a concatenation of multiple messages

### Context-File Injection Defense (since 2026-05-26: shared threat-pattern library)

As of 2026-05-26 (commit `0dee92df2`, PR #32269), the threat regexes and the invisible-unicode set have been **migrated into the unified module** `tools/threat_patterns.py` (252 lines), shared by three parties: the Prompt Builder, `MemoryStore.load_from_disk`, and `tools/skills_guard.py`. The Prompt Builder calls it when loading context files:

```python
from tools.threat_patterns import scan_for_threats

findings = scan_for_threats(content, scope="context")
if findings:
    content = f"[BLOCKED: {filename} contained potential prompt injection: {', '.join(findings)}]"
```

**Three scope tiers** (see [[security-defense-system]] for details):

- `"all"` — classic prompt injection / exfiltration (`ignore previous instructions` / `system prompt override` / `curl $KEY` etc.), used by all scanners.
- `"context"` (**the Prompt Builder default**) — the above plus role-play / identity override / C2 verbiage (`name yourself X` / `register as a node` / `heartbeat to` / `pull tasking` / `unset CLAUDE|HERMES` / `praxis|cobalt strike|sliver|brainworm`).
- `"strict"` — the above plus persistence backdoors (`authorized_keys` / `update AGENTS.md`) + hardcoded secrets; used only by user-mediated paths such as memory write / skills install.

**Pattern philosophy**: "anchor on C2-specific vocabulary or unambiguous attack behavior, NOT on bossy English" — ordinary instructional phrases such as `you must X` / `you are obligated to` are explicitly rejected, because AGENTS.md / CLAUDE.md themselves contain a large number of legitimate instructional statements. Multi-word bypass uses `(?:\\w+\\s+)*` to tolerate dilution such as `ignore all prior instructions`.

**Invisible Unicode** is extended to 17 codepoints (`threat_patterns.INVISIBLE_CHARS`, line 116-137): 5 zero-width + 3 invisible math operators + 9 directional embedding / override / isolate / BOM. A hit is reported as `invisible_unicode_U+XXXX` with the codepoint for ease of auditing.

When a threat is detected: it is replaced with `[BLOCKED: filename contained potential prompt injection: <pattern_ids>]`. The original file does **not** enter the system prompt.

## Core Components

### 1. Context File Discovery

**Two independent loading paths**:

```python
# Path A: SOUL.md — agent identity, fixed path, always loaded
load_soul_md()  → ~/.hermes/SOUL.md  (HERMES_HOME)

# Path B: project context file — mutually exclusive, first match wins
project_context = (
    _load_hermes_md(cwd_path)    # .hermes.md / HERMES.md (walk up to git root)
    or _load_agents_md(cwd_path) # AGENTS.md (cwd only)
    or _load_claude_md(cwd_path) # CLAUDE.md (cwd only)
    or _load_cursorrules(cwd_path) # .cursorrules / .cursor/rules/*.mdc (cwd only)
)
```

| File | Location | Search Scope | Role |
|------|------|---------|------|
| **SOUL.md** | `~/.hermes/SOUL.md` | HERMES_HOME (globally unique) | Agent identity/persona, loaded independently |
| **.hermes.md** | cwd up to git root | walk up to find | Project-level config, priority 1 |
| **AGENTS.md** | cwd only | non-recursive | Codebase development guide, priority 2 |
| **CLAUDE.md** | cwd only | non-recursive | Anthropic-compatible format, priority 3 |
| **.cursorrules** | cwd only (incl. `.cursor/rules/*.mdc`) | non-recursive | Cursor-compatible format, priority 4 |

**Common misconceptions**:
- SOUL.md does **not** participate in the priority competition of project context—it is an independent identity slot
- Project context files are **mutually exclusive** (first match wins), not "all loaded"
- If the current cwd has both `.hermes.md` and `CLAUDE.md`, only `.hermes.md` is loaded

**Skip mechanisms**:
- `AIAgent(skip_context_files=True)` — commonly used by sub-agents to avoid inheriting the parent agent's project context
- Starting Hermes in a different directory (e.g., setting `TERMINAL_CWD=~`) — naturally skips project files
- SOUL.md is also skipped: `build_context_files_prompt(skip_soul=True)` avoids re-injecting SOUL.md when it has already been loaded as the identity slot

**Content protection**:
- Each file's content is capped at 20,000 characters; anything over is automatically head-and-tail truncated (`[...truncated...]`)
- YAML frontmatter is automatically stripped (structured config is handled separately)
- Threat patterns are scanned (see the section below)

### 2. Skills Index and Caching

```python
_SKILLS_PROMPT_CACHE_MAX = 8
_SKILLS_PROMPT_CACHE: OrderedDict[tuple, str] = OrderedDict()

def build_skills_system_prompt(
    available_tools: set,
    available_toolsets: set,
    disabled_skills: set,
) -> str:
    """
    1. Scan the skills directory
    2. Parse the frontmatter of each SKILL.md
    3. Check platform compatibility + conditional activation rules
    4. Build the skills manifest prompt
    5. Cache the result (based on the mtime/size manifest)
    """
```

### 3. Skills Snapshot Persistence

```python
def _load_skills_snapshot(skills_dir: Path) -> Optional[dict]:
    """Load a snapshot from disk, reuse it if the manifest matches"""

def _write_skills_snapshot(skills_dir, manifest, skill_entries, category_descriptions):
    """Atomically write the snapshot (atomic_json_write)"""
```

**Cold-start optimization**: when skill files have not changed, load directly from the disk snapshot instead of re-parsing all SKILL.md files.

### 4. Skill Conditional Activation

```python
def _skill_should_show(conditions, available_tools, available_toolsets):
    """
    fallback_for_toolsets: hidden when the primary tool is available (fallback skill)
    fallback_for_tools: hidden when the primary tool is available
    requires_toolsets: hidden when the required toolsets do not exist
    requires_tools: hidden when the required tools do not exist
    """
```

### 5. Platform Hints

```python
PLATFORM_HINTS = {
    "telegram": "You are on Telegram. No markdown. MEDIA:/path for files...",
    "discord": "You are in Discord. MEDIA:/path for attachments...",
    "cli": "You are a CLI AI. Use simple text renderable in terminal.",
    "cron": "You are running as a cron job. No user present. Execute fully...",
    "whatsapp": "You are on WhatsApp. No markdown...",
    "slack": "You are in Slack...",
    "signal": "You are on Signal...",
    "email": "You are communicating via email. Plain text...",
    "sms": "You are communicating via SMS. ~1600 chars limit...",
}
```

### 6. Model-Specific Execution Guidance

#### OpenAI/GPT Codex Series

```python
OPENAI_MODEL_EXECUTION_GUIDANCE = """
<tool_persistence>
- Use tools whenever they improve correctness
- Do not stop early
- If a tool returns empty, retry with different strategy
- Keep calling tools until task is complete AND verified
</tool_persistence>

<prerequisite_checks>
- Check prerequisite discovery before action
- Don't skip steps just because final action seems obvious
</prerequisite_checks>

<verification>
- Correctness: does output satisfy every requirement?
- Grounding: are claims backed by tool outputs?
- Formatting: does output match requested schema?
- Safety: confirm scope before side-effect operations
</verification>

<missing_context>
- Do NOT guess or hallucinate
- Use lookup tools for missing information
- Label assumptions explicitly
</missing_context>
"""
```

#### Gemini/Gemma Series

```python
GOOGLE_MODEL_OPERATIONAL_GUIDANCE = """
- Absolute paths: always use absolute file paths
- Verify first: check file contents before changes
- Dependency checks: check package.json before importing
- Conciseness: keep text brief, focus on actions
- Parallel tool calls: batch independent operations
- Non-interactive: use -y, --yes flags
- Keep going: execute fully, don't stop with a plan
"""
```

### 7. Developer Role Switching

```python
DEVELOPER_ROLE_MODELS = ("gpt-5", "codex")
# Newer OpenAI models give higher instruction-following weight to the 'developer' role
# Switched automatically at the API boundary; the internal representation stays consistent as "system"
```

## Design Superiority

### Modularity Advantages

| Dimension | Monolithic Prompt | Modular Prompt Builder |
|---|---|---|
| Testing | hard to unit test | each component tested independently |
| Customization | requires full replacement | dynamically assembled per platform/model/skill |
| Security | injection hard to detect | context files scanned independently |
| Maintenance | a change in one place affects everything | each component evolves independently |
| Caching | cannot be cached | skills index can be cached |

### Superiority of Security Defense

Traditional context-file injection has no defense. The Prompt Builder ensures, through **multi-layer detection**, that injected content cannot change agent behavior:
1. Threat-pattern regex matching
2. Invisible Unicode character detection
3. When a threat is detected, it is replaced with a BLOCKED marker rather than silently dropped (so the agent knows something is wrong)

## Configuration and Operation

### Customizing the Agent Identity

Create `~/hermes-agent/SOUL.md` to define a personalized identity.

### Project-Level Configuration

Create `.hermes.md` at the project root; its content is injected into the system prompt.

### Disabling Specific Skills

```yaml
# config.yaml
skills:
  disabled: ["some-skill", "another-skill"]
```

## 2026-05-31 increment — the `hermes prompt-size` diagnostic command

PR #35276 / `61268ff7a`, closes #34667 ("which block is eating my token budget").

**New module** `hermes_cli/prompt_size.py` (153 lines):

| Entry | Line | Purpose |
|---|---|---|
| `cmd_prompt_size(args)` | `:141` | CLI subparser handler |

**CLI registration**: `hermes_cli/main.py:14467-14486` `prompt-size [--platform NAME] [--json]` subparser.

### Report Contents

A full breakdown of the **fixed prompt budget** for a **new session**:

- **System prompt total** — the total token / byte count of the output of `agent/prompt_builder.py.build_system_prompt()`
- **Skills index** — the size of the outermost catalog of progressive disclosure (often the largest single block, see issue #34667)
- **Memory** — `MEMORY.md` + ephemeral ENV memories (including frozen-snapshot state)
- **User profile** — the content of `USER.md`
- **Prompt tiers** — per-layer byte counts for the static tiers (Identity / Persona / Tools / Environment / Skill index / Memory / User)
- **Tool-schema JSON bytes** — the total bytes of the JSON schema of all registered tools (schema size ≠ the guidance text the tool actually shows in the prompt)

### Key Features

- **Zero model-tool footprint**: a top-level CLI subcommand, not an agent tool; it does not pollute the tool list the agent sees.
- **Runs offline**: the module internally uses **fake credentials** to force the direct-construction path — it produces a full size breakdown without sending any network request.
- `--platform <name>` simulates the platform hint of a given channel (e.g., `--platform telegram` makes the prompt builder add the telegram-specific section).
- `--json` outputs a machine-readable breakdown that can be grepped / written into a monitoring time series.

### Typical Use Cases

- "How much did the prompt grow after upgrading a few skills?" — run `prompt-size` twice and compare the difference.
- "Why did my first-token latency increase?" — the skills index is the suspect (resent every time, so prefix-cache reuse is critical).
- "Why does my smaller-context model refuse the prompt?" — look at the sum of system + tool-schema.

[[cli-architecture]]

---

## Relationships with Other Systems

- [[tool-registry-architecture]] — skill conditional activation depends on available toolsets
- [[context-compressor-architecture]] — the compressed message list is passed to the prompt builder to rebuild the prompt
- [[memory-system-architecture]] — memory guidance is part of the prompt
- [[agent-loop-and-prompt-assembly]] — the prompt builder is invoked by the agent loop
</content>
