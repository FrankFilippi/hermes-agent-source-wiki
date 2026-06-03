---
title: CLI Architecture and Terminal Interaction Design
created: 2026-04-07
updated: 2026-06-02
type: concept
tags: [architecture, cli, terminal, ux, tui, ink, setup, prompt-size, partial-compress, undo-rewind, desktop-cli, fuzzy-picker, unified-sessions-overlay]
sources: [cli.py, hermes_cli/, ui-tui/, tui_gateway/, hermes_cli/partial_compress.py, hermes_cli/prompt_size.py, hermes_cli/mcp_startup.py, apps/desktop/, hermes_state.py, ui-tui/src/lib/fuzzy.ts, web/src/lib/fuzzy.ts, ui-tui/src/components/activeSessionSwitcher.tsx]
---

> **v2026.4.30 ~ v2026.5.7 increment**:
>
> - **`hermes -z <prompt>` one-shot mode** (v2026.4.30+) — non-interactive one-shot, supports `--model` / `--provider` / `HERMES_INFERENCE_MODEL`.
> - **`hermes update --check`** (v2026.4.30+) preflight, opt-in pre-update HERMES_HOME backup.
> - **`hermes update --yes/-y`** skips interaction (#18261).
> - **`/goal`** (v2026.5.7+) — Ralph loop, cross-turn goal locking. Source `hermes_cli/goals.py` (535 lines). `/goal <text>` to set, `/goal resume` to continue, `/goal clear` to clear.
> - **`/new <session_name>`** (v2026.5.7+) accepts an optional session name (#19637).
> - **`/curator archive | prune | list-archived`** (v2026.5.7+) curator subcommands. Starting at `hermes_cli/curator.py:258`.
> - **i18n — 7 locales**: source `locales/` with `en/zh/ja/de/es/fr/uk/tr.yaml`. Enabled by the `display.language` config.
> - **100 new CLI startup tips** (#20168) covering cron / kanban / curator / plugins, etc.

# CLI Architecture and Terminal Interaction Design

## Design Rationale

Hermes actually has **two entirely independent CLI frontends** (sharing the same backend agent):

1. **Classic CLI** (`cli.py` + `hermes_cli/`) — Python `prompt_toolkit` + `rich`, the default `hermes` entry point.
2. **Ink TUI** (`ui-tui/` + `tui_gateway/`) — a React/Ink rewrite since v0.11.0, entered via `hermes --tui`. The Python side runs a JSON-RPC server (`tui_gateway/`), and the Ink Node process calls the agent over RPC.

> The Ink TUI is the v0.11.0 ~310-commit rewrite (@OutThisLife + Teknium). v0.12.0 achieved a ~57% cold-start speedup, and v0.14.0 cut a further −19 seconds.

## Classic CLI

Built on `prompt_toolkit` and `rich`.

## Core Components

```python
# cli.py
class HermesCLI:
    """Hermes CLI main class"""
    
    def __init__(self):
        self.agent = None
        self.config = load_cli_config()
        self.session_db = SessionDB(...)
        self.todo_store = TodoStore()
    
    def run(self):
        """Main loop"""
        while True:
            user_input = self._get_input()  # prompt_toolkit input
            if user_input.startswith("/"):
                self._handle_command(user_input)
            else:
                self._handle_message(user_input)
```

## Slash-Command List (v0.13.0)

`hermes_cli/commands.py` enumerates all slash commands; the CLI / gateway share the same surface. Highlighted additions:

| Command | Category | Description |
|------|------|------|
| `/goal <text\|pause\|resume\|clear\|status>` | Session | Persistent goal + Ralph loop; see [[goal-loop-architecture]] |
| `/subgoal <text\|remove N\|clear>` | Session | Append acceptance criteria to the active `/goal` |
| `/queue <prompt>` / `/q` | Session | Queue a prompt to run after the current turn, without preempting |
| `/steer <prompt>` | Session | Inject guidance into the running turn, surfaced after the next tool call |
| `/kanban <subcommand>` | Tools & Skills | Kanban operations (15+ verbs, see [[kanban-architecture]]) |
| `/curator archive\|prune\|list-archived` | Tools & Skills | v0.13.0 subcommand expansion |
| `/reload-skills` | Tools & Skills | rescan `~/.hermes/skills/`, without invalidating the prompt cache (v2026.4.23+) |
| `/reload-mcp` | Tools & Skills | rescan MCP servers; invalidates the cache, so it adds a confirmation |
| `/reload` | Tools & Skills | hot-load `.env` into the current session |
| `/mouse` | Configuration | turn off ConPTY's phantom mouse injection (@kevin-ho) |
| `/indicator <kaomoji\|emoji\|unicode\|ascii>` | Configuration | busy-indicator style |

`/queue` and `/steer` take effect under the same names in the ACP transport (`acp_adapter/server.py:1618` `_cmd_steer` / `1637` `_cmd_queue`), making them directly usable after a Zed / VS Code / JetBrains integration.

## `hermes -z` One-Shot Mode (v0.12.0)

Non-interactive CLI:

```bash
hermes -z "find largest file in /var/log"
hermes -z --model claude-sonnet-4.6 "summarise PR #123"
HERMES_INFERENCE_MODEL=gpt-5.5 hermes -z "..."
```

`#15702-#15704`, `#15841`, `#16539`, `#16566`. `hermes update --check` is a preflight; opt-in pre-update HERMES_HOME backup.

## Input System

```python
from prompt_toolkit import PromptSession
from prompt_toolkit.history import FileHistory
from prompt_toolkit.auto_suggest import AutoSuggestFromHistory

session = PromptSession(
    history=FileHistory("~/.hermes/input_history"),
    auto_suggest=AutoSuggestFromHistory(),
    completer=SlashCommandCompleter(),  # defined in hermes_cli/commands.py
)

user_input = session.prompt(get_active_prompt_symbol())  # prompt symbol configured via the skin engine
```

### Slash-Command Completion

```python
class SlashCommandCompleter(Completer):
    def get_completions(self, document, complete_event):
        text = document.text_before_cursor
        if text.startswith("/"):
            for cmd_name, cmd_def in COMMANDS.items():
                if cmd_name.startswith(text[1:]):
                    yield Completion(cmd_name, start_position=-len(text[1:]))
```

### Command Registry (`hermes_cli/commands.py:64+`)

`COMMAND_REGISTRY: list[CommandDef]` is the single source of truth **shared by CLI / Gateway / TUI**. `CommandDef` fields:

```python
@dataclass
class CommandDef:
    name: str                              # command name (without /)
    description: str                       # human-readable description
    category: str                          # "Session" / "Configuration" / "Info" etc.
    aliases: tuple[str, ...] = ()          # aliases ("reset" → "new")
    args_hint: str = ""                    # argument placeholder "<prompt>" / "[name]"
    subcommands: tuple[str, ...] = ()      # tab-completable subcommands
    cli_only: bool = False                 # CLI only
    gateway_only: bool = False             # gateway/messaging only
    gateway_config_gate: str | None = None # config dotpath; when truthy, a cli_only command is also enabled in the gateway
```

### Key Slash Commands (v0.13.0+ additions marked ★)

| Command | Function | Scope |
|------|------|------|
| `/new` (alias `/reset`) `[name]` | New session | both |
| `/topic [off\|help\|session-id]` ★ | Telegram DM topic mode | gateway only |
| `/clear` / `/redraw` ★ | Clear screen / force UI redraw (recover from terminal drift) | cli only |
| `/history` / `/save` | View / save history | cli only |
| `/retry` / `/undo` | Retry / undo | both |
| `/title [name]` ★ | Set session title | both |
| `/branch` (alias `/fork`) `[name]` ★ | Fork the session | both |
| `/compress [focus]` | Manual compression | both |
| `/rollback [number]` | List / restore checkpoint | both |
| `/snapshot [create\|restore <id>\|prune]` ★ (alias `/snap`) | Hermes config/state snapshot | cli only |
| `/stop` ★ | Kill all background processes | both |
| `/approve [session\|always]` / `/deny` ★ | Handle a pending dangerous command | gateway only |
| `/background <prompt>` ★ (aliases `/bg`, `/btw`) | Background prompt | both |
| `/agents` (alias `/tasks`) ★ | Show active agents + running tasks | both |
| `/queue <prompt>` ★ (alias `/q`) | Queue the next-turn prompt (without interrupting) | both |
| `/steer <prompt>` ★ | Inject a message between tool calls (without interrupting) | both |
| `/goal [text\|pause\|resume\|clear\|status]` ★ | Cross-turn persistent goal (Ralph loop) | both |
| `/status` | Session info | both |
| `/profile` ★ | Current profile name + home directory | both |
| `/sethome` ★ (alias `/set-home`) | Set the current chat as the home channel | gateway only |
| `/resume [name]` | Resume a named session | both |
| `/sessions` ★ | Browse + resume historical sessions | both |
| `/config` | Show the current config | cli only |
| `/model` (alias `/provider`) `[model] [--provider name] [--global]` | Switch model | both |
| `/personality [name]` | Set a predefined personality | both |
| `/statusbar` (alias `/sb`) | Toggle the context/model status bar | cli only |
| `/verbose` ★ | Cycle tool progress: off → new → all → verbose | cli only (`gateway_config_gate: display.tool_progress_command`) |

### `/goal` — Ralph Loop (v0.13.0+)

`hermes_cli/goals.py` implements `GoalManager`, making the Ralph loop a first-class primitive:

- After each turn ends, an auxiliary model judges — "was the goal satisfied by the last assistant response?"
- Not satisfied → inject a continuation prompt into the same session and keep going
- Termination conditions: goal complete / turn budget exhausted / user `pause` / `clear` / user sends a new message (preempt)
- **Zero system-prompt mutation, zero toolset swap** — the prompt cache is fully preserved
- A judge failure fails-OPEN (continue), with the turn budget as the backstop
- State is written to the SessionDB `state_meta` table under key `goal:<session_id>`, and `/resume` picks it up automatically

The CLI and gateway share the same `GoalManager`.

### Second Confirmation for Destructive Commands (v0.13.0+, PR #4069 / #22687)

Commands like `/clear` and `/new` that lose context now pop up a **confirmation dialog**, avoiding accidentally losing work.

## Display System

### KawaiiSpinner

```python
# agent/display.py
class KawaiiSpinner:
    """Animated loading indicator"""
    
    SPINNERS: dict          # 9 named animation sets ('dots', 'bounce', 'grow', ...)
    KAWAII_WAITING: list     # 10 multi-character kaomoji
    KAWAII_THINKING: list    # 15 multi-character kaomoji
    THINKING_VERBS: list    # 15 verbs ("pondering", "contemplating", "musing", "cogitating", "ruminating", ...)
    
    def show(self, message: str):
        """Show the loading animation"""
        # uses a Rich panel and animation
```

### Tool-Call Preview

```python
def build_tool_preview(tool_name: str, args: dict) -> str:
    """Build a tool-call preview"""
    preview = f"🔧 {tool_name}("
    for key, value in list(args.items())[:3]:
        preview += f"\n  {key}={preview_value(value)},"
    preview += "\n)"
    return preview

def get_cute_tool_message(tool_name: str) -> str:
    """Get a cute tool-execution message"""
    emoji = _get_tool_emoji(tool_name)
    return f"{emoji} Calling {tool_name}..."
```

### Specific Error on Tool Failure (2026-05-23, `094d732`)

`agent/display.py:+44` — the failure suffix on a tool-completion line now shows the **specific** error message (parsing the JSON `error`/`message` field), instead of uniformly printing `[error]`:

| Before | After |
|------|------|
| `┊ 📖 read foo.py 0.1s [error]` | `┊ 📖 read foo.py 0.1s [File not found: foo.py]` |

`agent/tool_executor.py:+2` passes the raw JSON result through to display, and the display layer does narrow-width truncation.

### Todo Progress Fraction (2026-05-23, `ffde8b7`)

`agent/display.py:+18` parses the summary of the `todo_tool` result, and the preview line shows `done/total fraction`:

```
read:  ┊ 📋 plan 3/4 task(s) 0.5s
write: ┊ 📋 plan update 3/4 ✓ 0.5s
```

When there are no completed tasks, it falls back to a plain count. +243 lines of tests cover the rendering.

### Decoupling `display.tool_progress: verbose` from root-logger DEBUG (2026-05-24, `c9b3eea`, #31379)

`cli.py:2860-2865`: a previous PR `6a1aa42` coupled `display.tool_progress="verbose"` (per-tool display of full args/results/think blocks) to `self.verbose` (root-logger DEBUG level), so a user who **merely wanted to see full tool calls** got the **entire process's DEBUG logs flooding in**.

After the fix:

- `self.verbose` controls only root-logger DEBUG.
- `self.tool_progress_mode = "off" | "new" | "all" | "verbose"` independently controls tool-call rendering.

`tui_gateway/server.py:+6` synchronously decouples the same.

## Skin Engine

```python
# hermes_cli/skin_engine.py
@dataclass
class SkinConfig:
    """Skin configuration dataclass"""
    ...

# module-level functions (not class)
def init_skin_from_config(): ...
def get_active_skin() -> SkinConfig: ...
def list_skins() -> list: ...
def set_active_skin(name: str): ...

# config example
# ~/.hermes/config.yaml
display:
  skin: "default"  # or a custom skin name
```

## The hermes send Subcommand

`hermes send` forwards script output / stdin pipe to any configured messaging platform. The command is registered in `hermes_cli/main.py` (`register_send_subparser`), implemented in `hermes_cli/send_cmd.py`, and is a thin wrapper over `tools.send_message_tool.send_message_tool`.

```bash
# pipe script output to a target
./build.sh 2>&1 | hermes send --to telegram

# send a file with a subject
hermes send --to email --file report.pdf --subject "Daily Report"

# list available targets
hermes send --list
```

Supports `--to`, `--file`, `--subject`, `--list`, piped stdin, threaded targets, and `#channel` channel-name resolution.

## Advantage Analysis

### Comparison with Other Agent Frameworks

| Feature | Hermes | Claude Code | Codex CLI |
|------|--------|-------------|-----------|
| Slash-command completion | ✅ automatic | ✅ | ❌ |
| Multi-line editing | ✅ | ✅ | ✅ |
| Input history | ✅ file-persisted | ✅ | ✅ |
| Animated loading | ✅ KawaiiSpinner | ✅ simple | ✅ simple |
| Theme system | ✅ Skin Engine | ❌ | ❌ |
| Tool-call preview | ✅ formatted | ✅ | ❌ |

## New Subcommands and Slash Commands in v0.12 - v0.14

### New hermes Subcommands

| Command | Introduced in | Description |
|------|---------|------|
| `hermes -z <prompt>` | v0.12.0 | One-shot non-interactive mode, paired with `--model` / `--provider` / `HERMES_INFERENCE_MODEL` |
| `hermes update --check` | v0.12.0 | preflight upgrade check + opt-in HERMES_HOME backup |
| `hermes curator {archive, prune, list-archived, backup, rollback}` | v0.12/v0.13 | Curator extension subcommands (see [[skills-system-architecture]]) |
| `hermes kanban {add, dispatch, claim, complete, reclaim, ...}` | v0.13.0 | Persistent Kanban CLI (see [[multi-agent-architecture]]) |
| `hermes proxy {start, status, list-providers}` | v0.14.0 | OpenAI-compatible local proxy: `hermes_cli/proxy/cli.py:30,78,102` |
| `hermes acp --setup-browser` | v0.14.0 | Zed ACP registry bootstrap for browser-tool installation |
| `pip install hermes-agent && hermes` | v0.14.0 | Officially listed on PyPI (`pyproject.toml:6` `name = "hermes-agent"`) |
| `hermes setup --portal` | v0.14.0 (2026-05-23) | One-click Nous Portal onboarding: OAuth + provider=nous + Tool Gateway opt-in; idempotent and repeatable (`hermes_cli/setup.py:3063-3173 _run_portal_one_shot`) |
| `hermes portal {status, open, tools}` | v0.14.0 (2026-05-23) | Thin surface for status/subscription page/Tool Gateway routing, defaulting to `status` (`hermes_cli/portal_cli.py:175-220`, registered at `hermes_cli/main.py:11877-11880`) |
| `hermes kanban promote <id> [reason ...] [--ids id...] [--force] [--dry-run] [--json]` | 2026-05-23 | Manual todo→ready recovery (used when the auto-promote daemon misses a parent task done), `--ids` for batch; `task_events kind="promoted_manual"` (distinguishing it from daemon auto-promoted). Source `hermes_cli/kanban.py:553-584` |
| `hermes skills audit [name] --deep` | 2026-05-23 | AST deep diagnostics (`tools/skills_ast_audit.py:84 ast_scan_path`) — on top of the regex Skills Guard, covers bypass patterns such as dynamic `importlib.import_module(computed)` / `getattr(obj, computed)`. The output is diagnostic hints and does not affect the install gate (see [[skills-system-architecture]]) |

### New Slash Commands (v0.13.0+)

`hermes_cli/commands.py`:

| Slash | Location | Description |
|------|------|------|
| `/goal <goal>` | `commands.py:105` | Lock a cross-turn persistent goal (Ralph loop), advanced by judge scoring until DONE (`hermes_cli/goals.py`) |
| `/subgoal {show, append, remove, clear}` | `commands.py:107` | Append success criteria to a running `/goal` mid-loop |
| `/handoff <profile>` | `commands.py:82` | Migrate the entire session in real time (the v0.14.0 upgrade migrates messages + tool calls + context together) |
| `/steer <text>` | `commands.py:103` | Inject corrective instructions into the running agent |
| `/queue <text>` | `commands.py:101` | Queue follow-up instructions into the in-flight agent |
| `/reload-skills` | v0.12.0 | rescan `~/.hermes/skills/` (without breaking the prompt cache) |
| `/reload` | v0.12.0 | `.env` hot reload (TUI also supports it) |
| `/mouse` | v0.12.0 | toggle ConPTY phantom-mouse injection |

## Nous Portal One-Click Onboarding (v0.14.0, 2026-05-23+)

PR #30860 (commit `b4cf5b6`) makes the Portal subscription a CLI first-class citizen, with three surfaces aimed at different users:

### `hermes setup --portal`

`hermes_cli/setup.py:3063-3173 _run_portal_one_shot`: a single command takes a new user from zero to a working Hermes:

1. Calls the path equivalent to `auth_add_command` to run the OAuth device flow (skipped if already logged in — `setup.py:3103-3110`)
2. `config.model.provider = "nous"`, letting the runtime pick the Nous default model (`setup.py:3155`)
3. `prompt_enable_tool_gateway(config)` with a single Y/n routes Web/Image/TTS/Browser all into the Portal (`setup.py:3164`)

OAuth failure / user cancellation / other exceptions each prompt independently, never silently falling back.

### `hermes portal {status, open, tools}`

`hermes_cli/portal_cli.py`:

| Subcommand | Behavior | Source |
|------|------|------|
| `status` (default) | Portal login + current inference provider + a 5-category routing summary of the Tool Gateway | `portal_cli.py:39-108` |
| `open` | `webbrowser.open("https://portal.nousresearch.com/manage-subscription")` | `portal_cli.py:111-123` |
| `tools` | List the five categories Web/Image/TTS/Browser/Modal + each category's partner + the current provider | `portal_cli.py:126-172` |

Defaults to dispatching `status` — same convention as gh / kubectl (`portal_cli.py:177-181`). Registered at `main.py:11877-11880`, and added to `_BUILTIN_SUBCOMMANDS` (`main.py:10657`) to prevent it from being overridden by the plugin-discovery fast path.

### Tool Picker "Nous-included" Marking

`hermes_cli/tools_config.py` (+44 lines):

- Logged into Nous → provider rows show a star ★ + the subtitle "Included with your Nous subscription" (`tools_config.py:1999-2015 managed_by_nous` check)
- Not logged in but prompted to enter a paid API key (Firecrawl/FAL/ElevenLabs/Browserbase, etc.) → a single faint-gray line "Available through Nous Portal subscription." (`tools_config.py:2430-2447 _show_portal_hint`), and only when that category has a Nous-managed sibling

The experience is entirely unchanged for non-subscriber users.

### Portal Request Tags (`agent/portal_tags.py`)

All requests sent to the Nous Portal uniformly carry `product=hermes-agent` + `client=hermes-client-v<__version__>` — 4 independent call sites historically drift (see PR #24194), so this module centralizes them (`portal_tags.py:37-65`). The version comes from the live `hermes_cli.__version__`, avoiding being precomputed into a constant.

## Native Windows Support (v0.14.0+)

`scripts/check-windows-footguns.py` + `pyproject.toml:60,66` (tzdata, psutil): runs natively on `cmd.exe` + PowerShell, **without WSL**. The full PowerShell installer includes MinGit auto-installation, Microsoft Store python stub detection, and a foreground Ctrl+C dance. This release is followed by 40+ Windows-only fixes (taskkill, native PTY, signal differences, path normalization, file-locking).

## OSC8 Clickable URLs (v0.14.0+)

In any OSC8-supporting terminal, URLs emitted by the agent are real hyperlinks: highlighted on hover, opened in the browser on click. iTerm2 / Kitty / Ghostty / modern Windows Terminal all support it.

## Security/UX Tweaks (2026-05-24)

| Change | Source | Description |
|------|------|------|
| `display.tool_progress: verbose` no longer turns on root DEBUG | `cli.py:2860-2865` + `tui_gateway/server.py:+6` | See above "Decoupling `display.tool_progress: verbose` from root-logger DEBUG" |
| TUI slash dropdown no longer truncates the last char of `/goal` | `tui_gateway/server.py:+7` + `ui-tui/src/components/appOverlays.tsx:+13` | prompt_toolkit `Completion.display` is `FormattedText` (a list subclass); the original JSON-RPC payload was written as `[["", "/goal"]]`, misaligning downstream (#31311) |
| TUI status bar adds a TTS indicator | `ui-tui/src/app/interfaces.ts:+3` + `useMainApp.ts:+12` | `/voice off` clears `HERMES_VOICE_TTS`; the frontend tracks `voiceTts` state |
| ZIP upgrade-failure tempdir no longer leaks | `hermes_cli/main.py:+7` | `shutil.rmtree` in `finally` (`2c34a7d`) |
| Strip null bytes before `.env` load | `hermes_cli/env_loader.py:+10` | A trailing null byte from an API-key copy-paste no longer makes `os.environ[k]=v` raise `ValueError: embedded null byte` (`75643a6`) |
| Qwen auth-status check verifies refresh capability | `hermes_cli/main.py` | An access token within its validity is not by itself sufficient to judge healthy (`e8fa415`) |
| `HERMES_SESSION_ID` synced between env and contextvar | `gateway/session_context.py:+15` | A session switch no longer drifts on the two sides (`86871ee`) |
| `display.tool_progress` tool-failure line shows the specific error | `agent/display.py:+44` | `094d732`, see above |
| `todo` shows `done/total fraction` | `agent/display.py:+18` | `ffde8b7`, see above |

## Internationalization (v0.13.0+)

`locales/` has **16 language YAMLs** in total (af, de, en, es, fr, ga, hu, it, ja, ko, pt, ru, tr, uk, zh, zh-hant); gateway + CLI static messages are translatable. The docs site takes zh-Hans.

## v0.14 Increment — 2026-05-27 (migrate xai / dashboard OAuth config / update --branch)

### `hermes migrate xai` — May 15 2026 Retired-Model Auto-Migration

`hermes_cli/migrate.py:cmd_migrate_xai` + `hermes_cli/xai_retirement.py` (253 lines, pure logic with no IO):

```bash
hermes migrate xai              # dry-run showing the replacement plan
hermes migrate xai --apply      # rewrite config.yaml in-place via ruamel round-trip (preserving comments/order)
hermes migrate xai --no-backup  # skip writing the .bak
```

- The retirement list comes from `https://docs.x.ai/developers/migration/may-15-retirement`
- Shares `find_retired_xai_refs(config)` with `hermes doctor` (`b4ba425`)
- Warns about retired models at chat startup (`a8a05c8`)

Subcommand registration: `hermes_cli/main.py:11265-11297`.

### `hermes update --branch <name>` + Post-Pull Syntax-Validate Auto-Rollback

- `feat(cli): add --branch flag to hermes update` (`51689a4`) — lets fork users pin to a custom branch
- `feat(update): syntax-validate critical files post-pull, auto-rollback on failure (#28669, aedb8ac)` — after pulling new code, run validations like `python -m py_compile`, `yaml.safe_load`, `json.loads`; on failure, git reset back to the original HEAD
- `fix: check upstream even when origin/main has no new commits` (`6f2a2f1`)
- `fix(update): bypass systemd RestartSec after graceful drain (#22101, d971b26)`
- `fix(update): quarantine hermes.exe vs concurrent Windows instance (#26670, 2a7308b)`
- `fix(entry-points): guard hermes_bootstrap import so partial updates don't brick hermes (#22091, 26bac67)`

### Dashboard OAuth Config Surface

See [[dashboard-auth-oauth-gate]]. Config keys exposed by the CLI:

```yaml
dashboard:
  oauth:
    client_id: agent:{agent_instance_id}   # required (Nous Portal style)
    portal_url: https://portal.example     # optional
  public_url: https://...                   # OAuth redirect_uri base override (Fly.io and other public deployments)
```

Environment-variable overrides (an empty value is treated as unset): `HERMES_DASHBOARD_OAUTH_CLIENT_ID` / `HERMES_DASHBOARD_PORTAL_URL` / `HERMES_DASHBOARD_PUBLIC_URL`.

### TUI Session Orchestrator (a new in-TUI multi-session view)

See [[2026-05-27-update#5-tui-session-orchestrator]]. `ui-tui/src/components/activeSessionSwitcher.tsx` (635 lines) + `tui_gateway/server.py +221` lines of new RPC. It can:
- list / activate / close / launch multiple in-process TUI sessions
- hydrate committed and in-flight output on switch
- a floating orchestrator overlay supporting mouse hit-testing
- the chrome area exposes a clickable live-session count

### Bitwarden EU + Self-Hosted Server URL

`bc3f1f4` (#31378): `secrets.bitwarden.server_url` config — EU = `https://vault.bitwarden.eu`, self-hosted = any private URL. Together with the earlier `feat(secrets): Bitwarden Secrets Manager integration with lazy bws install (#30035)` and `feat(secrets): label detected credentials with their source (Bitwarden) (#30364)`, this completes the Bitwarden integration matrix.

### Nix Package Variants

`9769794` "feat(nix): add #messaging and #full package variants (#33108)":
- `nix run github:NousResearch/hermes-agent#messaging` — all gateway-platform dependencies
- `nix run github:NousResearch/hermes-agent#full` — full features (including vision/voice/skills/...)

### API Server Trilogy

`gateway/platforms/api_server.py`:

- **Session controls** (`f7527b0`, +476 lines) — external clients CRUD sessions
- **`GET /v1/skills`** (#33016) — list installed skills (name/description/category), protected by `API_SERVER_KEY`
- **`GET /v1/toolsets`** (#33016) — list the `api_server` platform's resolved toolsets + the expanded tool names
- `/v1/capabilities` advertises `skills_api` + `toolsets_api` (`9622326`)
- The session chat API supports media input (`464b51d`)

### Performance Tweaks (v0.14 hot path)

- `load_config_readonly()` (`hermes_cli/config.py:4579`) — skipping the defensive deepcopy halves the cost of the per-API-call path in `hermes_cli/timeouts.py:22,51`, with a −47% reduction in per-conversation function calls in the agent loop (#28866)
- `perf(cli): skip eager plugin discovery on known built-in subcommands (#22120, 5089596)`
- `perf(cli): defer openai._base_client import via sys.meta_path finder (#28864, 784febe)`
- termux series fast-path (`a3beee4` / `6c3fd97` / `6dbbf20` / `c29b4f5`)

## Related Pages

- [[configuration-and-profiles]] — Configuration management and the Profile system
- [[hook-system-architecture]] — Hook and plugin extension system
- [[session-search-and-sessiondb]] — Session search and SessionDB
- [[voice-mode-architecture]] — Voice mode (Push-to-talk → STT → TTS)
- [[skin-engine]] — Skin/theme customization
- [[context-references]] — @file/@diff/@url reference system
- [[worktree-isolation]] — Git Worktree parallel isolation
- [[code-execution-sandbox]] — Code-execution sandbox
- [[multi-agent-architecture]] — `/goal`, `/handoff`, `/steer`, `/queue`, Kanban CLI
- [[smart-model-routing]] — `hermes proxy` OpenAI-compatible local proxy

## v0.15.1 Maintenance-Window Increment (2026-05-31, hermes `eb3cf9750`)

### Setup Refactor — Quick Setup Straight Through to Nous Portal (#35723, `de4f40ed0`)

On the first run, `hermes setup` no longer displays the full provider picker and goes directly to the Nous Portal:

- `hermes_cli/setup.py:3010` menu text `"Quick Setup (Nous Portal) — OAuth login, model & messaging (recommended)"`
- `hermes_cli/setup.py:3064 _run_first_time_quick_setup` calls `hermes_cli.main._model_flow_nous(config)` (line 3086-3087), covering both the **not-logged-in** path (device-code OAuth → curated Nous model) and the **already-logged-in** path (directly the curated picker).
- After completing, it **re-syncs the config dict from disk** (line 3096+), avoiding the stale-overwrite of #4172.
- The Terminal / defaults / messaging steps are unchanged.

### Full Setup Happy-Defaults

- Removed: the same-provider rotation pool / vision-backend picker / TTS sub-flow. Vision is auto-detected from the main provider; TTS defaults to Edge; rotation is moved into `hermes auth add`.
- The Terminal section retains the backend picker (default Local) + the necessary credentials (Modal token, SSH host/user/key, Daytona key).

### Pickers Migrated to curses (#35776, `087be0073` + `3463c97a3` + `8f4c8e7c8`)

The setup provider→model submenu and 3 similar pickers are migrated from `simple_term_menu.TerminalMenu` to curses; `3463c97a3` decodes raw arrow-key sequences (`\x1b[A/B/C/D`) in the `curses_radiolist` wrapper layer; `8f4c8e7c8` extracts a shared `_curses_menu_event_loop_driver` driver for reuse.

### `hermes prompt-size` Diagnostic Command (#35276, `61268ff7a`, closes #34667)

- `hermes_cli/prompt_size.py:141 cmd_prompt_size(args)` — a 153-line new module.
- `hermes_cli/main.py:14467-14486` subparser registration: `prompt-size [--platform NAME] [--json]`.
- Reports the breakdown of the **fixed prompt budget** of a new session: system prompt total / skills index / memory / user profile / prompt tiers / tool-schema JSON bytes.
- **Zero model-tool footprint**: a top-level CLI subcommand, not an agent tool.
- **Runs offline**: fake credentials force direct-construction, no network calls.

Observation: the skills index is usually the largest single block (the typical symptom of issue #34667).

### `/compress here [N]` (#35048, `bcc830100`)

The user selects the compression boundary. See [[context-compressor-architecture]]'s §2026-05-31 increment. The new module `hermes_cli/partial_compress.py` is 235 lines.

### Tool Gateway Always Shown + Login on Selection (#35792, `1fc7bdc5e`)

The Nous-managed Tool Gateway rows in the `hermes tools` list (Firecrawl / OpenAI TTS / Browser Use / FAL image / FAL video) were originally shown only when logged in; this is changed to **always visible**, and selecting one triggers the OAuth login flow. This lets users see these managed backends exist even during onboarding.

### Model Picker Multi-Endpoint Merge + Catalog TTL 24h→1h

- `93e6a05ef` (#35227) — merge a single provider across multiple endpoints into one row, letting the user pick the provider first and then the endpoint.
- `e1293bde4` (#35756) — the `model_catalog` disk-cache TTL goes from 24h → 1h, so a newly published `model-catalog.json` enters the picker within an hour.

### CLI Status Cluster

- **`/status` token label refinement** (`9d4c81130` + `2259c15e4`) — "Cumulative API tokens (re-sent each call)" replaces the misleading "Session usage (cumulative)".
- **CLI status-bar token sentinel clamp** (`f2d4cf4f7`, #35858) — `max(0, last_prompt_tokens or 0)`.
- **CLI context display synced with the preflight token estimate** (`897f9533e`, #35079).
- **Input area redraws after an inline submit of `/steer` and `/model`** (`04de307d6`, #34839).
- **OSC 11 bg-color probing no longer traps the user into a stray editor under SSH** (`5921d6678`, #35441).
- **oneshot failure stderr + rc=1** (`433bffff5`) + **empty response fails closed** (`9fbde54b5`).
- **uninstall cleans up Hermes-managed node/npm/npx symlinks** (`54aa4db1d`).

### Update / install Cluster

- **`uv tool upgrade` goes through the uv tool install path** (`1bdb29d93`, #29700)
- **pipx + `--system` fallback** (`2334228ec`)
- **launcher virtualenv passthrough to uv** (`14517ac1f`)
- **Windows launcher-shim excluded from the concurrent check** (`2475244ca`, #35257)
- **migration prompt list adds a new config key + a pure version-number bump skips** (`9ed9af2f7`, #35658)
- **pyproject vs `hermes_cli/__init__.py` version drift reported in `hermes doctor`** (`bb79bcde6`, #35142)
- **a container that is not a Docker image is not treated as an image update** (`c1b2d0917`, #35139)

### Process Title 'hermes' (`84ee80eb5`)

- `hermes_cli/main.py:68 _set_process_title()` — called at the earliest point of the `:11505 main()` entry.
- Strategy chain: `setproctitle` (opt-in) → `ctypes prctl(PR_SET_NAME)` on Linux → `pthread_setname_np` on macOS → Windows no-op.
- Any failure is silent and adds no new dependency.

### MCP Discovery No Longer Blocks agent-capable Startup (`0c6e133c0`)

New file `hermes_cli/mcp_startup.py` (59 lines) + 166 lines of tests: MCP server discovery is changed to a background task, avoiding blocking cold start. See [[mcp-and-plugins]].

### TUI Cluster

- **delegation nudges the `/agents` dashboard at launch** (`5a72e82fd` + `9d2571c86` + `e481b1533`)
- **WSL `131072x1` terminal-dimension clamp** (`b1d34cf6e`, #35657)
- **mouse-burst noise no longer jams the composer** (`cd067ab91`, #35512)
- **PowerShell clipboard switched to a base64 stdin flag** (`64998fa93` + `16882cfde`)

---

## 2026-06-01 Increment (hermes `b9646276f`)

### `hermes desktop` — Native Desktop App Entry Point (#20059, `51c68d4ab`)

**A third frontend added**: an Electron + React native desktop app, alongside the classic CLI and the Ink TUI. `hermes_cli/main.py:14716-14759 subparsers.add_parser("desktop", aliases=["gui"], ...)`:

```python
gui_parser = subparsers.add_parser(
    "desktop",
    aliases=["gui"],                            # gui is a one-release compatibility alias
    help="Build and launch the native desktop app",
    description=(
        "Launch the Hermes Electron desktop app. By default this installs "
        "workspace Node dependencies, builds the current OS's unpacked "
        "Electron app, then launches that packaged artifact."
    ),
)
gui_parser.add_argument("--skip-build", ...)        # skip npm install/package and launch directly
gui_parser.add_argument("--source", ...)            # electron . mode (apps/desktop/dist)
gui_parser.add_argument("--build-only", ...)        # called by installer --update
gui_parser.add_argument("--fake-boot", ...)         # deterministic startup delay (for testing the startup UI)
gui_parser.add_argument("--ignore-existing", ...)   # ignore an existing hermes CLI on PATH
```

The comment (same file, line 14718-14722) makes clear:

> _"The canonical name is 'desktop'; 'gui' is kept as a deprecated alias for one release. The Hermes-Setup.exe success screen tells users to run `hermes desktop` from a terminal, so the canonical name needs to be the one that appears in --help (argparse promotes the primary name; aliases stay hidden)."_

**Remote-backend mode** (WSL2 cross-boundary): the `HERMES_DESKTOP_REMOTE_URL` + `HERMES_DESKTOP_REMOTE_TOKEN` environment variables short-circuit the local Python subprocess spawn, letting the Electron renderer connect to an already-running `hermes dashboard` server. `waitForHermes()` is reused as a liveness probe (`/api/status`).

See [[2026-06-01-update#1-hermes-desktop-app]]. A standalone [[desktop-app-architecture]] concept page could be considered later.

### `/undo [N]` — N-Turn Soft-Delete + audit (#21910 + #36699)

Previously `/undo` was a single-turn hard truncation. It is now upgraded to: **soft-delete (active=0) + an N-turn parameter + editable prefill text + consistency across CLI/TUI/Gateway**.

CLI entry point `cli.py:7106 undo_last(n: int = 1, prefill: bool = True)` (verified by commit `3f7d1c801`):

```python
# cli.py:7106-7111
def undo_last(self, n: int = 1, prefill: bool = True):
    """undo_last — in-memory truncate + SQLite soft-delete + agent surgery
    (system-prompt invalidate, flush-index reset) + memory notify + editable
    buffer prefill. ``n`` defaults to 1 (the last exchange); ``/undo 3``
    backs up the last 3 user turns. ``prefill=False`` is used by checkpoint-
    rollback callers, etc.)
    """
```

slash parsing (`cli.py:8721-8728`):

```python
# Parse optional turn count: "/undo" → 1, "/undo 3" → 3.
try:
    n = int(_undo_parts[1])
except ValueError:
    print(f"(._.) Invalid count {_undo_parts[1]!r} — use /undo or /undo N.")
```

The underlying layer relies on the soft-delete primitive `hermes_state.py:2426 rewind_to_message` + the audit-only undo-of-undo at `:2513 restore_rewound`. In `hermes_cli/commands.py`, `/undo` adds `args_hint=[N]`.

The TUI side goes through the command.dispatch undo branch in `tui_gateway/server.py` (`243e836dc`): after the picker selects a user turn, it pushes the backed-up message text back to ui-tui as a prefill payload.

See [[2026-06-01-update#3-undo-n-三层落地]].

### `/clear`/`/new`/`/reset`/`/undo` Share Destructive Confirmation (v0.13.0+ continuing)

`cli.py:10557 / :10628 / :12944` verify: the 4 destructive slash commands share one set of second-confirmation + "Future ... will run without confirmation" silent-promise logic.

---

## 2026-06-02 Increment — Fuzzy Model Picker + Unified Sessions Overlay + TUI Exit Reset + Status-Bar Wave

### Fuzzy Model Picker (WebUI + TUI shared algorithm)

3 commits (`7527e7ae feat: fuzzy search for the model picker (WebUI + TUI)` + `53f598e7 feat(cli): add fuzzy search helpers for curses pickers` + `0fdab53e feat(cli): ranked fuzzy search in the curses model picker`), 5 files **+696 / -55**.

#### New Modules

| File | Lines | Description |
|---|---|---|
| `web/src/lib/fuzzy.ts` | **192** | algorithm body (WebUI) |
| `ui-tui/src/lib/fuzzy.ts` | **177** | mirror (TUI/curses pack) |
| `ui-tui/src/lib/fuzzy.test.ts` | **109** | 15 tests |

#### Scoring Contract (excerpted from `web/src/lib/fuzzy.ts:53-119 fuzzyScore(target, query)`)

| Rule | Score |
|---|---|
| exact match | +20 |
| prefix match | +8 |
| word-boundary match (after `-` / `_` / `/`) | +3 |
| contiguous run | +5 |
| first char hit | +5 |
| gap penalty | -3 (cap) |

Returns `null` if not a subsequence.

#### Multi-Token AND (`:126-157 fuzzyScoreMulti`)

After whitespace splitting, all must hit — the query `clad snnt` hits `claude-sonnet`, and `g4o` hits `gpt-4o`.

#### Generic ranker (`:168-192 fuzzyRank<T>(items, query, toText)`)

Returns `RankedItem[]` (by score desc), with a matched-positions array for `<mark>` highlighting.

#### Integration

- **WebUI** (`web/src/components/ModelPickerDialog.tsx:12,160-165,171-178`) — provider rank (concatenating name+slug+model list) + model rank + `<mark>` highlighting
- **TUI** (`ui-tui/src/components/modelPicker.tsx +197 lines`) — provider stage + model stage dual filtering, type-to-filter, Backspace editing, Ctrl+U clear, Esc only clears (does not return) when the filter is non-empty

### Unified Sessions Overlay + `/model` Single Naming (TUI #37112, `fabca0bd`)

17 files **+480 / -347**. **Two things done together**:

1. **Deprecation of the `/provider` alias**:
   - `hermes_cli/commands.py:126 CommandDef("model", ...)` still exists
   - `apps/desktop/src/lib/desktop-slash-commands.ts` synchronously deletes `/provider` from PICKER_OWNED_COMMANDS
   - `tests/test_tui_gateway_server.py` flips the assertion: from "provider alias exists" → "provider alias gone"

2. **`/resume` cold-start browser + `/sessions` live switcher merged** (`ui-tui/src/components/activeSessionSwitcher.tsx 394 lines`):

| Line | Element |
|---|---|
| `:60-66` | `sessionRowKindAt(index, liveCount)` → `'new'` (top) / `'live'` (next liveCount rows) / `'history'` (the rest) |
| `:68-84` | `relativeSessionAge(ts)` → `today` / `yesterday` / `{days}d ago` |
| `:87-89` | `resumableHistory(history, live)` — dedupe already-live by **id**; after closing they reappear in history |

**armed-delete tracks the session id, not the row index** — the **reordering** of the 1.5s live-status polling does not let a delete operation target the wrong object (a key robustness fix).

Command routing (`ui-tui/src/app/slash/commands/session.ts:99-122`):

| Form | Behavior | Busy guard |
|---|---|---|
| no-arg `/resume` / `/sessions` / `/session` / `/switch` | Open the overlay | ✗ |
| `/resume <id\|title>` / `/sessions <id>` | Immediately resume a cold session | ✓ (`guardBusySessionSwitch`) |
| `/resume new` / `/sessions new` | Create a live session in the background | ✗ |

Switching live ↔ live is **not guarded** (concurrency allowed).

### TUI Exit Resets Terminal Modes (`038ed94a fix(cli): reset terminal input modes on TUI exit to stop focus/mouse leaks`)

On TUI exit, reset the focus / mouse-tracking modes (previously toggles like `DECSET ?1004` were not rolled back on exit → after exiting, the shell received escape sequences as interference). Merge `a6b6afdf`.

### Status Bar 10-Item Improvement Run

`2f171743` / `e59b815c` / `899e8b90` / `1d7a1c00` / `13a2350c` / `9cb7d40d` / `e25b2a6e` / `7d51cd75 (merge)` — on a narrow screen status/model takes priority over cwd; busy reservation is width-aware per `/indicator-style`; `FaceTicker` is consistent with the reservation; `fmtCwdBranch` default behavior is preserved, with cwd truncation at the status-bar call site; busy/duration reservation is derived from `fmtDuration`.

### CLI Multimodal-Message Prepend Made Safe

- `043350df fix(cli): prepend queued notes safely to multimodal messages` — `_prepend_note_to_message()` no longer breaks a multimodal content block
- `c35ede78 refactor(cli): normalize note and avoid blank lines in prepend helper`
- `a26a12ad test(cli): cover _prepend_note_to_message str/list handling`

See [[2026-06-02-update#7-tui-单一-model--统一-sessions-浮层]] / [[2026-06-02-update#9-model-picker-模糊搜索]] / [[2026-06-02-update#25-tui-状态栏-wave]] / [[2026-06-02-update#27-cli-memory-小修]].

---

## Related Files

- `cli.py` — classic CLI main class (660KB; a large monolithic file)
- `hermes_cli/main.py` — entry point and subcommands
- `hermes_cli/commands.py` — slash-command definitions (lines 82, 101, 103, 105, 107 are additions)
- `hermes_cli/goals.py` — `/goal` Ralph loop implementation
- `hermes_cli/kanban.py` — Kanban CLI (2677 lines)
- `hermes_cli/proxy/` — OpenAI-compatible local proxy (v0.14.0+)
- `hermes_cli/portal_cli.py` — `hermes portal {status,open,tools}` thin surface (2026-05-23+)
- `hermes_cli/setup.py:3010,3064` — Quick Setup (Nous Portal) entry (2026-05-31+)
- `hermes_cli/partial_compress.py` — `/compress here [N]` module (235 lines, 2026-05-29+)
- `hermes_cli/prompt_size.py` — `hermes prompt-size` diagnostic (153 lines, 2026-05-30+)
- `hermes_cli/mcp_startup.py` — MCP discovery non-blocking background task (59 lines, 2026-05-30+)
- `hermes_cli/main.py:14716-14759` — `hermes desktop` subcommand registration (2026-05-31+)
- `apps/desktop/` — Electron + React desktop app (2026-05-31+, 442 files, the third frontend)
- `apps/bootstrap-installer/` — Tauri Windows installer (bundles Python+Git, no admin required)
- `hermes_state.py:288,2426,2513,2537` — `messages.active` soft-delete + rewind primitives (2026-06-01+)
- `cli.py:7106 undo_last(n, prefill)` — `/undo [N]` implementation (2026-06-01+)
- `web/src/lib/fuzzy.ts` / `ui-tui/src/lib/fuzzy.ts` — **NEW 2026-06-02** fuzzy scoring matcher (192/177 lines + 15 tests, WebUI + TUI shared algorithm)
- `ui-tui/src/components/activeSessionSwitcher.tsx` — **NEW 2026-06-02** unified Sessions overlay (394 lines, merging `/resume` + `/sessions`)
- `agent/runtime_cwd.py` — **NEW 2026-06-02** Agent working-directory single source of truth (affects system_prompt + prompt_builder + cross-session ContextVar)
- `agent/portal_tags.py` — Portal request-tag centralization point (`product=hermes-agent` + `client=hermes-client-v<ver>`)
- `hermes_cli/dump.py` — `hermes dump` environment summary (plain text, for debugging/filing issues)
- `agent/display.py` — display system
- `hermes_cli/skin_engine.py` — skin engine
- `locales/` — 16 language YAMLs
