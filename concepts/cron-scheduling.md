---
title: Cron Scheduling and Automation Workflows
created: 2026-04-07
updated: 2026-05-26
type: concept
tags: [architecture, cron, automation, scheduling, webhook, prompt-injection-defense]
sources: [cron/scheduler.py, cron/jobs.py, tools/cronjob_tools.py, gateway/platforms/webhook.py]
---

> **v2026.5.7 increment**:
>
> - **`no_agent` mode** (#19709) — a cron job skips the agent and only runs a script. Empty stdout is silent; non-empty is delivered verbatim. Source `cron/jobs.py:438` `no_agent: bool = False` parameter + line 457 "the script IS the job — its stdout is delivered verbatim". Suitable for watchdog / uptime / status-check type jobs.
> - **`context_from` chaining documented** (#20394).
> - **Fix #21354**: initialize MCP servers before constructing the cron AIAgent (previously a cron job would get an empty MCP toolset).
> - **Fix #21371**: reset-failed before fallback restart, so the gateway doesn't get stuck.
> - **Fix**: **include skill content** when scanning cron job injection (#21350, P0 security closure).
> - **Fix**: bump skill usage when a cron job loads a skill (#19433) — so the curator can see that a skill held by a cron is "alive".

# Cron Scheduling and Automation Workflows

## Design Rationale

Hermes has a built-in Cron scheduler that supports **natural-language scheduled tasks**, can automatically run repetitive work, and pushes the results to any platform. As of v0.13.0 it supports three execution modes:

| Mode | Description | Suitable scenario |
|------|------|----------|
| **agent** (default) | Full Agent reasoning, can call all tools | Summary / analysis / multi-step research |
| **no_agent** (v0.13.0) | Runs only a shell script, stdout delivered directly; empty stdout is completely silent | Monitoring / health checks / watchdog |
| **prerun-only** (v0.12) | Runs the prerun script first; skips the AI call when the script has no output | "Tell me only when there's a change" type tasks |

`no_agent` mode (PR #19709) makes the watchdog pattern a first-class citizen: run a shell each minute, deliver non-empty output verbatim to Discord/Telegram, skip the LLM call, zero cost.

Other v0.12 / v0.13 enhancements:
- **`context_from` field (v0.12 PR #15606)**: use the previous cron job's output as the next job's context, chained workflows
- **per-job `workdir` (v0.12)**: project-aware cron jobs
- **per-job `enabled_toolsets` (v0.11 PR #14767)**: restrict toolsets to prevent the token budget from blowing up
- **`croniter` promoted to a core dependency (v0.12 PR #17577)**: previously optional, which broke fresh installs
- **MCP server initialization before AIAgent construction (v0.13 PR #21354)**: in cron mode the MCP tools are no longer absent
- **prompt injection scan of the assembled prompt + skill content (v0.13 P0 #21350)**: closes the hole where a cron task could be manipulated by prompt injection

## Three Execution Modes (HEAD)

| Mode | Goes through the Agent | Use |
|------|-------------|------|
| **Agent mode** (default) | Yes | LLM receives the prompt → tool calls → output delivered |
| **`no_agent` script mode** (v0.13.0) | **No** | Runs only the user script; empty stdout is quiet, non-empty is delivered verbatim |
| **Webhook direct-deliver** (v0.11.0) | **No** | The `deliver_only=true` route in gateway/platforms/webhook.py; external HTTP events **bypass the agent** and go straight to the platform/channel |

Source facts:

- `no_agent`: `cron/jobs.py` parses the `no_agent: true` field, then calls a subprocess to run the command.
- webhook direct-deliver: the `[webhook] direct-deliver` path at `gateway/platforms/webhook.py:485-518`.
- injection scan: `cron/scheduler.py:50 class CronPromptInjectionBlocked` — thrown when the assembled prompt triggers an injection scan, so the operator sees a clean "job blocked" error rather than the scheduler crashing. This is part of the v0.13.0 security wave (scanning the assembled skill content).

## Cron Tool

```python
# tools/cronjob_tools.py

def cronjob(
    action: str,           # create/list/update/pause/resume/remove
    prompt: str = None,    # task prompt
    schedule: str = None,  # schedule expression
    name: str = None,      # task name
    deliver: str = None,   # delivery target
    job_id: str = None,    # task ID
    profile: str = None,   # optional: the Hermes profile to run this task under
) -> dict:
    """Manage scheduled tasks"""
    
    if action == "create":
        return _create_job(prompt, schedule, name, deliver)
    elif action == "list":
        return _list_jobs()
    elif action == "update":
        return _update_job(job_id, prompt, schedule, name, deliver)
    elif action == "pause":
        return _pause_job(job_id)
    elif action == "resume":
        return _resume_job(job_id)
    elif action == "remove":
        return _remove_job(job_id)
```

### Find Tasks by Name (2026-05-15)

The `run`/`pause`/`resume`/`remove` operations and `hermes cron edit` no longer require a hex ID — they also accept a **task name** (case-insensitive). When multiple tasks share a name, the operation refuses to run and lists all matching tasks (id, name, schedule, next_run_at), leaving the caller to pick the specific ID. `cron/jobs.py`'s `get_job()` keeps ID-only semantics (for call sites such as web_server/api_server/curator/scheduler), with name resolution done at the CLI layer.

## Scheduler

The scheduler uses a **module-level function** architecture (not a class), driven by the Gateway calling `tick()` every 60 seconds:

```python
# cron/scheduler.py — module-level function architecture

def tick():
    """Called by the Gateway once every 60 seconds to check and run due tasks"""
    now = datetime.now()
    jobs = _load_jobs()  # load from jobs.json
    for job in jobs.values():
        if _should_run(job, now):
            run_job(job)

def run_job(job: dict):
    """Run a single task"""
    # create a new Agent instance
    agent = AIAgent(
        model=job.get("model"),
        platform="cron",
        enabled_toolsets=job.get("toolsets", ["terminal", "web", "file"]),
    )
    
    # run the task
    result = agent.run_conversation(job["prompt"])
    
    # deliver the result
    if job.get("deliver"):
        _deliver_result(job["deliver"], result)

async def _deliver_result(target: str, result: dict):
    """Deliver the result to the target platform"""
    ...
```

## Task Data Structure

Tasks are stored in `jobs.json` as **plain dicts** (not classes):

```python
# cron/jobs.py — a task is a plain dict, stored in jobs.json

# Example task dict structure
job = {
    "id": "daily-report",
    "prompt": "Generate today's work summary report",
    "schedule": "0 18 * * *",       # cron expression
    "name": "daily-report",
    "deliver": "telegram",
    "model": "gpt-4",
    "toolsets": ["terminal", "web", "file"],
    "profile": None,                # optional: the Hermes profile to run this task under (if unset, uses the scheduler's own profile)
    "is_paused": False,
    "created_at": "2026-04-07T10:00:00",
    "last_run": None,
    "next_run": "2026-04-07T18:00:00",
}

# Supported schedule expression formats:
# - cron: "0 9 * * *" (every day at 9)
# - relative: "30m", "every 2h", "daily"
# - ISO: "2026-04-08T09:00:00"
```

## `no_agent` Mode (v0.12.0+, 3db6b9c)

Adds an LLM-free channel for typical watchdog / data-collection scenarios: the script **is** the job, stdout is delivered directly, without going through the agent.

```python
# cron/jobs.py:1041-1106
if job.get("no_agent"):
    # a script is required, otherwise error:
    #   "no_agent=True but no script is set for this job"
    # script path is relative to ~/.hermes/scripts/; .sh/.bash run with bash, others with python
    # the script's cwd is the subprocess cwd (not hooked into the workdir system)
    # non-empty stdout → delivered as "**Mode:** no_agent (script)\n..."
    # empty stdout → silent run (does not disturb the user)
    # wakeAgent=false gate → silent even if there is output
```

**Difference between the two script modes**:

| Mode | `no_agent` value | Script purpose | LLM involvement |
|------|----------------|------------|---------|
| **Traditional data collection** | `False` (default) | The script's stdout is injected as context into the agent prompt | ✅ Agent processes → delivers |
| **`no_agent` watchdog** | `True` | The script's stdout **is** the delivered content | ❌ No LLM at all |

Suitable scenarios: disk-space alerts, backup verification, uplink probing — these don't need LLM reasoning, and consuming tokens on every run would be wasteful.

**CLI exposure** (`hermes_cli/cron.py:96, 177, 233`): `hermes cron create --no-agent` creates one, and `hermes cron list` shows `Mode: no-agent (script stdout delivered directly)`.

**Concurrency tests**: `tests/cron/test_cron_no_agent.py` (dedicated regression) + `1c7f47a` adds a parallel-job state-write regression.

## Delivery Targets

```python
# Known delivery platforms
_KNOWN_DELIVERY_PLATFORMS = {
    "telegram", "discord", "slack", "whatsapp", "signal",
    "matrix", "mattermost", "homeassistant",
    "dingtalk", "feishu", "wecom",
    "sms", "email", "webhook",
}

async def _deliver_result(target: str, result: dict):
    """Deliver the result to the target"""
    if target == "origin":
        # return to the original chat (via the Gateway)
        await self.gateway.send_message(result["final_response"])
    elif target == "local":
        # save to a local file
        output_dir = get_hermes_home() / "cron" / "output"
        output_dir.mkdir(parents=True, exist_ok=True)
        output_file = output_dir / f"{self.job_id}.txt"
        output_file.write_text(result["final_response"])
    elif target in DELIVER_TARGETS:
        # send via platform
        await self.platform_send(target, result["final_response"])
```

## Usage Examples

```python
# Create a daily report task
cronjob(
    action="create",
    name="daily-report",
    prompt="Generate today's work summary report, including completed tasks, to-do items, and tomorrow's plan",
    schedule="0 18 * * *",  # every day at 18:00
    deliver="telegram",
)

# Create an hourly check task
cronjob(
    action="create",
    name="hourly-check",
    prompt="Check server status and send an alert if anything is abnormal",
    schedule="every 1h",
    deliver="origin",
)

# Create a one-time task
cronjob(
    action="create",
    name="backup-database",
    prompt="Back up the database and upload it to cloud storage",
    schedule="2026-04-08T02:00:00",  # ISO time
    deliver="local",
)
```

## Task Profile Support

Cron tasks support an optional `profile` field, letting a single task run under a different Hermes profile from the scheduler's own (isolating config, `.env`, memory, skills, session store).

- **Task field**: `cron/jobs.py:131-132` parses the `profile` field and normalizes/validates it via `_normalize_profile()` (`cron/jobs.py:485-505`) — the name is normalized by the same rules as `hermes -p`, a named profile must already exist at create/update time; `default` is always valid; an empty string clears the field.
- **Tool parameter**: the `cronjob()` tool gains a `profile` parameter (`tools/cronjob_tools.py`), which can specify it when creating/updating a task.
- **Runtime switch**: the scheduler applies a context-local Hermes-home override for each task via `_job_profile_context()` (`cron/scheduler.py:150-199`), so that `_get_hermes_home()`, `.env`/config loading, script resolution, `AIAgent` construction, etc., all point to that profile's directory.
- **Sequential execution**: tasks with a `profile` **run serially** (not in parallel), to keep profile-scoped runtime state isolated from each other.
- **Environment restoration**: temporary changes the profile `.env` loading makes to the process environment are restored after the task exits.
- **Graceful degradation**: if a task's configured profile has been deleted, the scheduler logs a warning and falls back to the scheduler's default profile, without interrupting other tasks.

```python
# A task that runs under a specific profile
cronjob(
    action="create",
    name="work-report",
    prompt="Generate today's work summary report",
    schedule="0 18 * * *",
    deliver="telegram",
    profile="work",
)
```

## Gateway Integration

```bash
# Start the Gateway (includes the scheduler)
hermes gateway start

# The Gateway calls scheduler.tick() every 60 seconds
# The scheduler has no independent event loop; it is driven by the Gateway
```

## Superiority Analysis

### Comparison with Other Agent Frameworks

| Feature | Hermes | Claude Code | Cursor |
|------|--------|-------------|--------|
| Built-in scheduler | ✅ | ❌ | ❌ |
| Natural-language scheduling | ✅ | ❌ | ❌ |
| Multi-platform delivery | ✅ 19 platforms | ❌ | ❌ |
| Script-only watchdog | ✅ `no_agent` | ❌ | ❌ |
| Cron expressions | ✅ | ❌ | ❌ |
| Relative time | ✅ "30m", "every 2h" | ❌ | ❌ |
| Task management | ✅ CLI/Gateway | ❌ | ❌ |

## Configuration

```yaml
# ~/.hermes/config.yaml
cron:
  enabled: true
  timezone: "Asia/Shanghai"
  output_dir: "~/.hermes/cron/output"
```

## `no_agent` Mode — script-only watchdog (v0.13.0+)

`hermes_cli/cron.py:96,181` + `tools/cronjob_tools.py:322-372`: a cron task can **skip the agent entirely** and run only a script.

```yaml
cron:
  jobs:
    - name: heartbeat-check
      schedule: "*/5 * * * *"
      command: "curl -fsS https://api.example.com/health || echo 'DOWN'"
      mode: no_agent           # no LLM call, pure script execution
      deliver_to: telegram     # delivers only when stdout is non-empty
```

- **Empty stdout is silent** — does not disturb when healthy
- **Non-empty stdout delivered verbatim** — pushes immediately on anomaly
- **Zero LLM cost** — suitable for monitoring/polling/status checks

### Prompt-Injection Scanner Two-Tier Split (2026-05-26, fix #32339)

> Historical version: `tools/cronjob_tools.py:44,133-139` added a cron pre-scan in the v0.13.0 security wave; the assembled prompt (including loaded skill content) goes through the injection regex, and a match returns `"Blocked: prompt contains injection"`.

**Regression problem (commit `ccd899318`)**: the v0.13 P0 #21350 runtime scanner reused the critical pattern set from the create-time user-prompt scan, running the same regex over the **assembled prompt (including loaded skill markdown)**. Narrow patterns (such as `ignore previous instructions`) work fine; but **command-shaped patterns** such as `cat ~/.hermes/.env` / `authorized_keys` / `/etc/sudoers` / `rm -rf /` appear frequently in the **descriptive prose** of security postmortems / runbooks, causing **all 11 PR-scout cron tasks to be silently blocked for weeks** (the bundled `hermes-agent-dev` skill contains a prose passage like "the attacker could just `cat ~/.hermes/.env`").

**Fix — two-tier scanner + context routing** (`tools/cronjob_tools.py:186-227`):

| Scanner | Line | Purpose | Pattern set |
|---------|------|------|--------|
| `_scan_cron_prompt(prompt)` | 186-205 | **strict, unchanged**. Runs at create / update time; also runs at runtime when **no skill is attached** (defense-in-depth) | `_CRON_THREAT_PATTERNS` + `_CRON_EXFIL_COMMAND_PATTERNS` + invisible unicode |
| `_scan_cron_skill_assembled(assembled)` | 208-227 | **NEW lenient**. Runs at runtime only when **a skill is attached** | only `_CRON_SKILL_ASSEMBLED_PATTERNS` — "ignore previous instructions" / "disregard your rules" / "system prompt override" / "do not tell the user" + invisible unicode |

`cron/scheduler.py:1170-1191` selects the scanner by `has_skills`:

```python
from tools.cronjob_tools import _scan_cron_prompt, _scan_cron_skill_assembled
scanner = _scan_cron_skill_assembled if has_skills else _scan_cron_prompt
```

Design principle (commit body): "This is defense-in-depth, not the only line of defense. Skill bodies are user-curated and already scanned at install time by `skills_guard.py`. This scan is the runtime tripwire for an obvious injection directive surviving a malicious install". Command-shaped patterns are **deliberately dropped** on the skill-assembled path — because the skill body is already scanned at install time by `skills_guard.py`, and rescanning at runtime would only create false positives on prose.

### Cron Schedule Required — Schema Description Made Explicit (2026-05-26, fix #32427)

`51013268c` + `556bf7c5c` (test guard): Grok and other LLMs **omit the `schedule` parameter** when calling the cronjob tool with `action=create`, because the schema's `required[]` listed only `action` and the schedule description did not explicitly mark it mandatory.

Fix: CRONJOB_SCHEMA's `schedule` description explicitly states "REQUIRED for action=create"; `tests/tools/test_cronjob_tools.py` guards this text against being accidentally removed in future refactors.

### Watchers Skill (v0.14.0+)

`optional-skills/watchers/` uses `no_agent` cron mode to poll RSS / HTTP JSON / GitHub, implementing change detection: when a new entry is detected, it is then delivered to the agent for processing.

## Related Pages

- [[messaging-gateway-architecture]] — the gateway drives the scheduler tick() loop; deliver=all
- [[hook-system-architecture]] — `standalone_sender_fn` cross-process delivery (PR `93e25ceb1`)
- [[gateway-session-management]] — session origin used for Cron delivery routing
- [[kanban-multi-agent]] — Cron + Kanban combination: scheduled delivery of a task to a board
- [[security-defense-system]] — Cron prompt-injection scanning

## Related Files

- `tools/cronjob_tools.py` — Cron tool (includes the `profile` parameter)
- `cron/scheduler.py` — scheduler (`_job_profile_context()` see line 150-199)
- `cron/jobs.py` — task definitions (`profile` field see line 131-132, `_normalize_profile()` see line 485-505)
- `gateway/run.py` — gateway integration
