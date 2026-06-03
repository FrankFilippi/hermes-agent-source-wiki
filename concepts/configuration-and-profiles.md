---
title: Configuration Management and Multi-Profile Architecture
created: 2026-04-07
updated: 2026-04-09
type: concept
tags: [architecture, configuration, profile, isolation]
sources: [hermes_cli/profiles.py, hermes_cli/config.py, hermes_cli/main.py, hermes_cli/gateway.py, hermes_constants.py, plugins/memory/honcho/cli.py, agent/prompt_builder.py]
---

# Configuration Management and Multi-Profile Architecture

## Overview

Hermes manages complex multi-dimensional configuration through **layered configuration + Profile isolation**. The Profile is the core design — each Profile is a fully independent `HERMES_HOME` directory with its own configuration, memory, sessions, skills, gateway, and scheduled tasks.

## Configuration Layers

```text
Priority from low to high:
  1. Hardcoded defaults        (hermes_cli/config.py DEFAULT_CONFIG)
  2. User configuration file   (~/.hermes/config.yaml)
  3. Environment variables     (.env file + shell environment variables)
  4. CLI arguments             (--model, --provider and other command-line arguments)
  5. Profile override          (HERMES_HOME environment variable pointing to a different directory)
```

## Configuration File Structure

Hermes has two sets of configuration files with different responsibilities:

| File | Stores | How it takes effect |
|------|--------|---------|
| `.env` | API Keys, sensitive credentials | Environment variable injection |
| `config.yaml` | Runtime behavior configuration | Read by `load_config()` |

```yaml
# ~/.hermes/config.yaml core configuration items
model:
  default: "anthropic/claude-opus-4.6"
  provider: "auto"
  base_url: "https://openrouter.ai/api/v1"

terminal:
  backend: "local"
  cwd: "."
  timeout: 180

compression:
  enabled: true
  threshold: 0.50
  summary_model: "google/gemini-3-flash-preview"

memory:
  memory_enabled: true
  user_profile_enabled: true
  memory_char_limit: 2200
  user_char_limit: 1375
  nudge_interval: 10
  flush_min_turns: 6
```

## Multi-Profile Architecture

### Core Principle

All Hermes modules resolve paths through `get_hermes_home()`:

```python
# hermes_constants.py — the globally unique source of paths
def get_hermes_home() -> Path:
    return Path(os.getenv("HERMES_HOME", Path.home() / ".hermes"))
```

Switching Profiles = changing the `HERMES_HOME` environment variable. 119+ files in the codebase call `get_hermes_home()`; when the Profile switches, all paths are automatically redirected, without any module needing to be aware that Profiles exist.

### Directory Structure

```text
~/.hermes/                              ← "default" Profile (backward compatible)
  active_profile                        ← sticky default pointer (stores the Profile name)
  config.yaml, .env, SOUL.md            ← configuration for the default Profile
  memories/, sessions/, skills/          ← data for the default Profile
  state.db                              ← database for the default Profile
  profiles/                             ← root directory for named Profiles
    coder/                              ← named Profile (becomes HERMES_HOME when active)
      config.yaml                       ← independent model/terminal/compression configuration
      .env                              ← independent API Keys
      SOUL.md                           ← independent Agent identity definition
      memories/MEMORY.md, USER.md       ← independent persistent memory
      sessions/                         ← independent session logs
      skills/                           ← independent skill set
      state.db                          ← independent SQLite database
      honcho.json                       ← independent Honcho configuration
      logs/, cron/, skins/, plans/, workspace/
    ops/                                ← another Profile
      ...

~/.local/bin/
  coder   → #!/bin/sh\nexec hermes -p coder "$@"
  ops     → #!/bin/sh\nexec hermes -p ops "$@"
```

**The internal structure of every Profile is identical**, containing the following directories: `memories`, `sessions`, `skills`, `skins`, `logs`, `plans`, `workspace`, `cron`.

### Profile Activation Flow

```text
hermes -p coder chat
       │
       ▼
_apply_profile_override()          ← at module level in main.py, runs before any import
       │
       ├─ parse sys.argv to find the -p/--profile argument
       ├─ not found → read ~/.hermes/active_profile (sticky default)
       │
       ▼
os.environ["HERMES_HOME"] = "~/.hermes/profiles/coder"
       │
       ▼
get_hermes_home() → returns the Profile directory
       │
       ▼
All modules automatically operate on the coder Profile
(config, memory, skills, gateway, session all isolated)
```

Key point: `_apply_profile_override()` runs at the **module level**, before all `import`s — because many modules cache `HERMES_HOME` at import time.

### CLI Commands

```bash
# Create
hermes profile create coder              # blank Profile + seed built-in skills
hermes profile create coder --clone      # clone config.yaml + .env + SOUL.md + memory
hermes profile create coder --clone-all  # full copy of all state (excluding runtime files)
hermes profile create coder --no-alias   # do not generate a wrapper shortcut command

# Use
hermes -p coder chat                     # start with the specified Profile
coder chat                               # quick launch via wrapper
hermes profile use coder                 # set as sticky default

# Manage
hermes profile list                      # view the status of all Profiles
hermes profile show coder                # detailed information (model/gateway/skill count)
hermes profile rename coder developer    # rename
hermes profile alias coder --name dev    # custom alias
hermes profile export coder              # export to tar.gz
hermes profile import archive.tar.gz     # import
hermes profile delete coder              # delete (requires confirmation)
```

### Profile Naming Rules

```text
Regex: ^[a-z0-9][a-z0-9_-]{0,63}$
  ✅ coder, ops-team, dev2, my_profile
  ❌ Coder (uppercase), -ops (leading hyphen), hermes (reserved name), chat (conflicts with subcommand)
```

Reserved names: `hermes`, `default`, `test`, `tmp`, `root`, `sudo` + all hermes subcommand names.

### Clone Behavior

| Mode | What is copied |
|------|---------|
| `--clone` | config.yaml, .env, SOUL.md, MEMORY.md, USER.md |
| `--clone-all` | full copytree (excluding runtime files such as gateway.pid) |
| No argument | only creates the directory structure + seeds built-in skills |

Memory files (MEMORY.md / USER.md) are copied along with `--clone`. As the source code comment notes: "Memory files are part of the agent's curated identity — just as important as SOUL.md for continuity."

### Export/Import Security

**Sensitive files excluded on export:**
- `.env` (API Keys)
- `auth.json` (OAuth tokens)
- `state.db` (may contain sensitive conversations)
- various caches (image_cache, audio_cache, checkpoints)

**Security checks on import:**
- reject path traversal attacks (`../`)
- reject absolute paths (`/etc/passwd`)
- reject Windows drive letters (`C:\`)
- reject symbolic links
- only allow regular files and directories

## Interplay Between Profiles and Subsystems

### Gateway Isolation

Each Profile can independently run its own Gateway (Telegram/Slack, etc.):

```text
default Profile  → hermes-gateway          (service name)
coder Profile    → hermes-gateway-coder    (service name with suffix)
```

- PID files operate within their respective HERMES_HOME and do not conflict with each other
- systemd/launchd service names automatically carry the Profile suffix
- If two Profiles use the same Bot Token, the second Gateway is intercepted and reports an error

### Honcho Memory Isolation

Each Profile has an independent host block in Honcho:

```text
default → hermes          (host key)
coder   → hermes.coder    (host key with suffix)
```

The AI Peer is isolated per Profile (independent user modeling), but the workspace is shared (all Profiles see the same user's observation data).

When a new Profile is created, the Honcho configuration is automatically cloned; during `hermes update`, the Honcho host blocks of all Profiles are automatically synchronized.

### SOUL.md Identity

Each Profile has its own `SOUL.md` defining the Agent's identity and behavioral norms. `prompt_builder.py` loads it via `get_hermes_home() / "SOUL.md"`, automatically pointing to the corresponding file after a Profile switch.

### Skill Synchronization

`hermes update` automatically synchronizes built-in skills to **all** Profiles:

```text
hermes update
  → update the current Profile's skills
  → scan all other Profiles
  → run seed_profile_skills() for each Profile
  → user-customized skills are not overwritten
```

Skill seeding is executed via a **subprocess** (not in-process), because `sync_skills()` caches HERMES_HOME at the module level.

### Banner and Prompt

- The startup Banner shows the current Profile name (when not default)
- The CLI input prompt carries the Profile prefix: `coder >` instead of `>`
- The Gateway supports the `/profile` command to view the current Profile

## Typical Usage Scenarios

```bash
# Scenario: isolation by function
hermes profile create coder --clone       # daily development
hermes profile create ops --clone         # operations tasks
hermes profile create research --clone    # research and investigation

# Configure different security boundaries separately
hermes -p coder config set terminal.backend local
hermes -p ops config set terminal.backend docker
hermes -p research config set terminal.backend ssh

# Configure different models separately
hermes -p coder config set model.default "anthropic/claude-opus-4.6"
hermes -p research config set model.default "google/gemini-2.5-pro"

# Run their respective Gateways separately
hermes -p coder telegram &
hermes -p ops telegram &
```

## Relationship to Multi-Agent

Multiple Profiles can be regarded as Hermes' **second multi-Agent approach**. In-session multi-agent (delegate_task) suits "parallel division of labor within a single task", while multiple Profiles suit "long-term isolation of different functional roles". The two are complementary:

- delegate_task sub-agents **inherit the parent agent's terminal backend** and cannot switch isolation levels per task
- multiple Profiles can **independently configure the backend** for each role (coder uses local, ops uses docker)
- the trade-off is that multiple Profiles have no automatic collaboration; the user must switch manually

See → [[multi-agent-architecture]]

## Related Pages

- [[multi-agent-architecture]] — in-session multi-Agent (delegate_task / MoA / Background Review)
- [[terminal-backends]] — terminal backend selection (a Profile can configure a different backend for each role)
- [[memory-system-architecture]] — memory system (each Profile has its own MEMORY.md / USER.md)
- [[skills-system-architecture]] — skills system (each Profile has its own skill set)
- [[credential-pool-and-isolation]] — credential isolation
- [[hook-system-architecture]] — Hook system (Gateway Hooks isolated per Profile)

## Key Source Files

| File | Responsibility |
|------|------|
| `hermes_constants.py` | `get_hermes_home()` — global source of paths |
| `hermes_cli/profiles.py` | Profile CRUD, export/import, alias management |
| `hermes_cli/main.py` | `_apply_profile_override()` — Profile activation at startup |
| `hermes_cli/config.py` | `load_config()` — reads the Profile-scoped config.yaml |
| `hermes_cli/gateway.py` | Gateway service name suffix, PID isolation |
| `plugins/memory/honcho/cli.py` | Honcho host block isolation per Profile |
| `agent/prompt_builder.py` | SOUL.md loaded per Profile |
