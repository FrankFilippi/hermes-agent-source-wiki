---
title: Messaging Gateway Architecture
created: 2026-04-07
updated: 2026-06-02
type: concept
tags: [gateway, architecture, module, telegram, discord, messaging, qq, teams, line, simplex, ntfy, wecom, proxy, api-server, debounce, dm-topic, stream-event-protocol, per-platform-streaming]
sources: [gateway/run.py, gateway/platforms/, gateway/platforms/api_server.py, gateway/delivery.py, gateway/platforms/telegram.py, gateway/stream_events.py, gateway/stream_dispatch.py, plugins/platforms/, hermes_cli/config.py, gateway/platforms/wecom_callback.py]
---

# Messaging Gateway Architecture

## Overview

The Gateway is Hermes Agent's **unified messaging gateway**. As of 2026-05-24 it supports **23 messaging platforms** (including 6 plugin platforms: IRC / Teams / Google Chat / LINE / SimpleX Chat / **ntfy**), managing the connections and message dispatch of all platforms from a single process.

## Architecture

```
gateway/
├── run.py              # main loop, slash commands, message dispatch
├── session.py          # SessionStore — conversation persistence
├── delivery.py         # message delivery
├── config.py           # gateway config
├── hooks.py            # hook system
├── pairing.py          # DM pairing
├── status.py           # status management
├── mirror.py           # cross-platform mirroring
├── sticker_cache.py    # sticker cache
├── stream_consumer.py  # streaming consumption
├── channel_directory.py # channel directory
├── platform_registry.py # platform plugin registry (PlatformRegistry)
├── slash_access.py     # per-platform admin/user slash-command tiering
├── shutdown_forensics.py # shutdown diagnostics/forensics records
└── platforms/          # platform adapters
    ├── telegram.py
    ├── telegram_network.py
    ├── discord.py
    ├── slack.py
    ├── whatsapp.py
    ├── signal.py
    ├── email.py
    ├── sms.py
    ├── matrix.py
    ├── mattermost.py
    ├── dingtalk.py
    ├── feishu.py
    ├── wecom.py
    ├── weixin.py
    ├── bluebubbles.py
    ├── homeassistant.py
    ├── webhook.py
    ├── msgraph_webhook.py
    ├── api_server.py
    ├── msgraph_webhook.py   # MS Graph webhook (v0.13.x+)
    ├── yuanbao.py / _media / _proto / _sticker
    └── base.py

plugins/platforms/         # plugin-ized platforms (v0.13.x+)
├── irc/                   # IRC (reference implementation)
├── line/                  # LINE Messaging API
├── google_chat/           # Google Chat
├── teams/                 # Microsoft Teams
└── simplex/               # SimpleX Chat
```

## Platform Support

### Built-in messaging platforms (gateway/platforms/)

The `Platform` Enum in source `gateway/config.py:82-111` explicitly lists all built-in members. The table below removes the non-user-conversation platforms `LOCAL` / `WEBHOOK` / `API_SERVER` / `MSGRAPH_WEBHOOK` / `WECOM_CALLBACK`, leaving **17**:

| Platform | Type | Features |
|------|------|------|
| Telegram | Bot API | groups/DMs, voice transcription, stickers, proxy support, link-preview control, `allowed_chats` |
| Discord | Bot API | servers/DMs, voice channels, Slash Commands, `DISCORD_ALLOWED_ROLES` (guild-scoped since v0.13, closing the CVSS 8.1 cross-guild DM bypass), channel_prompts |
| Slack | Bot API | Workspace integration, Thread support, `strict_mention`, `channel_skill_bindings`, `allowed_channels` |
| WhatsApp | Bridge (Node.js) | groups/DMs, allowlist, since v0.13 **rejects strangers** by default + never replies in self-chat |
| Signal | Bot API | encrypted messages, native formatting, reply quoting, reactions (v2026.4.23+) |
| Email | IMAP/SMTP | email interaction |
| SMS | Twilio | text messages, character limit |
| Home Assistant | WebSocket | smart-home events |
| Matrix | E2E encryption | decentralized messaging, `allowed_rooms` |
| Mattermost | Bot API | self-hosted team messaging, `allowed_channels` |
| DingTalk | Stream | enterprise messaging, QR-code auth, require_mention + allowed_users access control |
| Feishu/Lark | Stream | enterprise messaging, `require_mention`, an operator-configurable bot admission policy (v0.13) |
| WeCom | Stream | WeCom messaging, QR-code bot creation (v2026.4.18+) |
| BlueBubbles | REST + Webhook | iMessage (macOS), tapback, read receipts |
| WeChat | iLink Bot API | long-polling for incoming messages, AES-128-ECB media encryption, QR login |
| QQ Bot | Official API v2 | WebSocket inbound (C2C/group/channel/DM) + REST outbound, voice transcription (Tencent ASR), allowlist + DM pairing |
| Webhook | HTTP | external event reception |
| **Tencent Yuanbao** | API | native text+media delivery, sticker support (v2026.4.23+) |
| **IRC** (plugin) | TLS asyncio | zero external dependencies, TLS, PING/PONG, nick collision, NickServ, channel addressing (v2026.4.23+, reference implementation) |
| **Microsoft Teams** (plugin) | Graph + Webhook | landed as a plugin in v0.12 → end-to-end in v0.14: auth + webhook listener + pipeline + delivery (`plugins/teams_pipeline/`) |
| **Google Chat** (plugin) | API | the 20th platform (v0.13, `plugins/platforms/google_chat/`) |
| **LINE** (plugin) | Messaging API | mainstream messaging in Japan/Korea/Taiwan (v0.14, `plugins/platforms/line/`) |
| **SimpleX Chat** (plugin) | decentralized, no ID | privacy-focused (v0.14, `plugins/platforms/simplex/`) |
| **Google Meet** (plugin) | OpenAI Realtime + Node bot | meeting access: transcription + follow-up (v0.12, `plugins/google_meet/`) |
| **ntfy** (plugin) | HTTP streaming sub + POST publish | the 23rd platform. `plugins/platforms/ntfy/`, zero extra dependencies (httpx only), no native user identity — each topic is treated as a single trusted channel (2026-05-23) |

> After being turned back into plugins, the gateway core converged from 21 if/elif branches to a single registry lookup; a new platform requires 0 code changes to the core.

## v0.13+ Enhancement Summary

| Enhancement | Description |
|------|------|
| **Session auto-resume** | automatically resume unfinished sessions after a gateway restart (`#21192`) |
| **Unified allowlist** | Slack/Telegram/Mattermost/Matrix/DingTalk all support `allowed_channels`/`allowed_chats`/`allowed_rooms` (`#21251`) |
| **WhatsApp rejects strangers by default** | reject strangers by default (the v0.13 security wave) |
| **Discord history backfill** | read message history on first joining a channel/thread (`#25984`) |
| **Discord role-allowlist guild-scoped** | fixes the CVSS 8.1 cross-guild DM bypass |
| **Native multi-image delivery** | full parity on Telegram/Discord/Slack/Mattermost/Email/Signal (`#17909`) |
| **FLAC audio routing** | + Telegram document fallback (`#17833`) |
| **`/handoff` live model/persona/profile switching** | without losing any message/tool call (`#23395`) |
| **`clarify` native buttons** | Telegram + Discord multi-choice uses platform buttons (`#24199/#25485`) |
| **Telegram skip-STT audio path + 2GB cap** | via the local Bot API server |
| **`ignore_root_dm` + lobby** | centralizes Telegram system commands (`c931dad1d`) |
| **`disable_topic_auto_rename`** | Telegram |
| **`pin incoming user message`** | Telegram |
| **`require_mention`** | Signal group chats reply only when @-mentioned |
| **QQBot native approval keyboard** | aligned with the Telegram / Discord UX (`#21342/#21353`) |
| **Deliverable mode** | any surface can ship a native artifact (`#27813`) |
| **i18n** | 7 locales: zh / ja / de / es / fr / uk / tr |

### Bundled platform plugins (plugins/platforms/)

`gateway/platform_registry.py` introduces the `PlatformRegistry` singleton + the `PlatformEntry` dataclass, letting anyone integrate a new platform as a **pure plugin**, without modifying the gateway core code.

Currently there are 5 plugin platforms under `plugins/platforms/`: `irc`, `line`, `google_chat`, `simplex`, `teams`. They self-register via `ctx.register_platform()` and are auto-discovered by a filesystem scan at startup (`Platform._missing_()` creates an identity-stable pseudo-member for bundled plugins).

```python
# plugin registration entry point (hermes_cli/plugins.py provides ctx.register_platform)
def register(ctx):
    ctx.register_platform(
        name="line",
        label="LINE",
        adapter_factory=create_line_adapter,
        check_fn=check_line_available,
        validate_config=validate_line_config,
        required_env=["LINE_CHANNEL_ACCESS_TOKEN", "LINE_CHANNEL_SECRET"],
        install_hint="pip install line-bot-sdk",
    )
```

### `PlatformEntry` metadata fields (gateway/platform_registry.py:37-143)

| Field | Role |
|------|------|
| `adapter_factory` / `check_fn` / `validate_config` / `is_connected` | factory + health check |
| `required_env` / `install_hint` / `setup_fn` | installation / configuration helpers |
| `allowed_users_env` / `allow_all_env` | `_is_user_authorized` integration |
| `max_message_length` / `pii_safe` / `emoji` | display / privacy / smart chunking |
| `allow_update_command` | whether this platform may trigger `/update` |
| `platform_hint` | platform-behavior hint injected into the system prompt |
| `env_enablement_fn` ⭐ | reads from env vars and returns a dict to seed into `PlatformConfig.extra` (v0.13) |
| `cron_deliver_env_var` ⭐ | the `*_HOME_CHANNEL` env name; lets `cron.scheduler` recognize `deliver=<name>` as a valid target (v0.13) |
| `standalone_sender_fn` ⭐ | out-of-process delivery: opens a temporary connection to send when cron runs in a standalone process, supporting OAuth refresh (v0.13) |

`env_enablement_fn` / `cron_deliver_env_var` / `standalone_sender_fn` are platform-plugin hooks extracted in v0.13 that give plugin platforms **full parity**: cron deliver, env-only setup status display, and out-of-process send all work normally.

### Key Refactor Points

| Module | Refactor |
|------|------|
| `Platform` enum (`gateway/config.py:82-176`) | `_missing_()` accepts unknown strings, scanning `plugins/platforms/` + the runtime registry to create a cached pseudo-member (`Platform('irc') is Platform('irc')` is always true) |
| `GatewayConfig.from_dict` | parses plugin platform names from config.yaml, no longer rejecting unknown platforms |
| `_create_adapter()` in `gateway/run.py` | checks the registry first, falling through to the built-in if/elif chain on a miss (line 5167) |
| `get_connected_platforms()` | delegates unknown platforms to the registry |
| `PluginContext.register_platform()` | mirrors the `register_tool()` / `register_hook()` pattern |
| `_apply_env_overrides` | calls `entry.env_enablement_fn()`, so `gateway status` can see env-only config (v0.13) |

### The 5 Plugin Platform Implementations (HEAD)

| Plugin | Files / Lines | Key Capabilities |
|------|------------|---------|
| `plugins/platforms/irc/` | adapter.py | TLS asyncio, zero external dependencies (v0.11.0) |
| `plugins/platforms/teams/` | adapter.py (1197) + standalone `plugins/teams_pipeline/` (2436) | Bot Framework + MS Graph, meeting convening / transcription / summary (v0.14.0) |
| `plugins/platforms/google_chat/` | adapter.py (3342) + oauth.py | Chat API + OAuth (v0.13.0, the 20th platform) |
| `plugins/platforms/line/` | adapter.py (1638) | LINE Messaging API (v0.14.0) |
| `plugins/platforms/simplex/` | adapter.py (746) | decentralized, no user ID (v0.14.0) |
| `plugins/platforms/ntfy/` | adapter.py (582) + plugin.yaml (56) | HTTP streaming subscribe + POST publish; zero extra dependencies; **81 new tests**; landed on 2026-05-23 via the three-commit chain `b10f17b`→`6a8e131`→`3b096d6` (first built-in, then refactored into a plugin, then hardened to expose 401/404 fatal errors) |

### Subsequent Plugin Platforms (v0.12 → v0.14)

- **Microsoft Teams** (`plugins/platforms/teams/` + `plugins/teams_pipeline/`, complete pipeline since v0.12.0, end-to-end in v0.14.0) — the full Microsoft Graph stack (`tools/microsoft_graph_auth.py` + `tools/microsoft_graph_client.py` + `gateway/platforms/msgraph_webhook.py`)
- **Google Chat** (`plugins/platforms/google_chat/`, v0.13.0) — the 20th platform
- **LINE** (`plugins/platforms/line/`, v0.14.0) — Japan/Korea/Taiwan
- **SimpleX Chat** (`plugins/platforms/simplex/`, v0.14.0) — privacy-first, decentralized
- **ntfy** (`plugins/platforms/ntfy/`, 2026-05-23) — HTTP-only push notifications, the 23rd platform

### Discord Channel History Backfill (v0.14.0+)

`gateway/platforms/discord.py:3683,3692,4784`: on first joining a Discord channel/thread, **read back recent messages** as context, avoiding "what were we talking about?". On by default.

### Cross-Platform Unified Allowlist (v0.13.0+)

The `allowed_channels` / `allowed_chats` / `allowed_rooms` config covers Slack, Telegram, Mattermost, Matrix, and DingTalk (`gateway/platforms/dingtalk.py:392-496`) — a unified hard-gate ACL.

### Discord DM Roles Guild-scoped (v0.13.0+)

`gateway/platforms/discord.py:508 dm_role_auth_guild`, `:2206-2235`: closes the CVSS 8.1 cross-guild DM bypass. The allowlist is bound to a specific guild and can no longer be borrowed by other servers.

### WhatsApp Rejects Strangers by Default (v0.13.0+)

`gateway/platforms/whatsapp.py:236-239`: `dm_policy: open | allowlist | disabled` (default open, but the SECURITY release notes mention "strangers rejected by default" — used together with the `allow_from`/`group_allow_from` allowlists). `group_policy` controls groups in sync.

### Native button UI for `clarify` (v0.14.0+)

`tools/clarify_gateway.py:48`: the Telegram + Discord adapters override `send_clarify` to render inline buttons (e.g., Telegram's `InlineKeyboardMarkup`). Tap to answer—especially good on mobile.

### `[[as_document]]` Skill Media-Routing Directive (v0.13.0+)

`gateway/run.py:11159,11163` + `gateway/platforms/base.py:2133,2154-2157,3160-3174`: skills can add `[[as_document]]` inside the content to force the gateway, on supported platforms, to deliver the output as a document (rather than an inline message).

### Full Coverage of 12 Platform-Plugin Integration Points

`feat: complete plugin platform parity` (2e20f6ae2) + `feat: final platform plugin parity` (e464cde58) make plugin platforms behave identically to built-in platforms:
- webhook delivery, PLATFORM_HINTS, `get_connected_platforms`, cron delivery, dynamic toolset generation, the setup wizard, etc.
- bundled plugin platforms (such as IRC, Teams, LINE, Google Chat) auto-load at startup (`feat(plugins): bundled platform plugins auto-load by default`, 4d36349)

### Already-Bundled Platform Plugins (v0.12.0+)

The platform plugins shipped with the source code under the `plugins/platforms/` directory:

| Plugin Directory | Platform | Key Source | Notes |
|---------|------|---------|------|
| `irc/` | IRC | `adapter.py` | the first reference implementation, zero external dependencies |
| `teams/` | Microsoft Teams | `adapter.py` (Bot Framework) | Adaptive Card approvals, threading via `app.reply()`, local images go through attachment (avoiding failed Markdown-link rendering) |
| `line/` | LINE | `adapter.py` (LINE Messaging API SDK) | free reply-token first + Push API fallback; for slow responses (`LINE_SLOW_RESPONSE_THRESHOLD` seconds, default 45s) it pushes Template Buttons postback to let the user re-acquire a free token |
| `google_chat/` | Google Chat | `adapter.py` + `oauth.py` | Pub/Sub pull (the same shape as Slack Socket / Telegram long-poll, no public URL needed); `/setup-files` per-user OAuth enables native file attachments |

### Multi-Platform Access Control (v0.13.0)

The `allowed_channels` / `allowed_chats` / `allowed_rooms` config options are extended to Slack, Telegram, Mattermost, Matrix, and DingTalk (`#21251`).

Source verification:

- `gateway/platforms/slack.py:_slack_allowed_channels()` (line 3010)
- `gateway/platforms/mattermost.py:712` `allowed_channels` / `MATTERMOST_ALLOWED_CHANNELS`
- `gateway/platforms/dingtalk.py:_dingtalk_allowed_chats()` (line 392)

When non-empty, it acts as a **hard allowlist**—messages received from a channel / chat / room not in the list are all dropped, with no response.

### Security: Discord role-allowlist changed to guild-scoped (v0.13.0)

The comment at `gateway/platforms/discord.py:2130` quoted directly:

> Voice inputs always originate from a specific guild (guild_id is in scope). Pass it so role checks are guild-scoped and not cross-guild.

Fixes the CVSS 8.1 cross-guild DM bypass: previously the role allowlist was *global* — a role in guild A could open the door for a user in guild B. Now `_is_allowed_user(user_id, guild=..., is_dm=...)` must be passed the guild context (`discord.py:2134`, `2349`).

### `[[as_document]]` Media-Routing Directive (v0.13.0)

`gateway/platforms/base.py:2095-2119`: when the string `[[as_document]]` appears in a skill's output, the gateway switches all image attachments to **document delivery** (for cases like Signal / certain enterprise platforms that need to preserve original image detail), then strips the directive string from the visible text. Declared once, it covers all image paths in that response.

### Gateway = Plugin Host (v0.12.0+)

Since v0.12.0 the gateway officially became a **plugin host**:
- Drop-in messaging adapters live outside the core
- Microsoft Teams is the first plugin-shipped platform (introduced in v0.12.0, end-to-end completed in v0.14.0)
- Third parties adding a new platform **do not need to fork the repo**, they only drop a `plugins/platforms/<name>/` directory

## Platform Adapter Base Class

```python
# gateway/platforms/base.py
class BasePlatformAdapter(ABC):
    """Platform adapter base class"""
    
    def __init__(self, config: dict, gateway):
        self.config = config
        self.gateway = gateway
        self.platform_name = self.__class__.__name__.lower()
    
    async def start(self):
        """Start the platform connection"""
        raise NotImplementedError
    
    async def stop(self):
        """Stop the platform connection"""
        raise NotImplementedError
    
    async def send_message(self, chat_id: str, text: str, **kwargs):
        """Send a message"""
        raise NotImplementedError
    
    async def handle_message(self, event: MessageEvent):
        """Handle an incoming message"""
        await self.gateway.process_event(event)
```

## Message Processing Flow

```
User sends a message
  ↓
platform adapter receives it
  ↓
create a MessageEvent
  ↓
GatewayRunner.process_event(event)
  ↓
parse slash commands (if any)
  ↓
find or create a Session
  ↓
call the AIAgent
  ↓
get the response
  ↓
send the reply back via the platform adapter
```

## Session Management

```python
# gateway/session.py
class SessionStore:
    """Conversation persistence storage"""
    
    def get_or_create_session(self, chat_id, platform):
        """Get or create a session"""
    
    def save_session(self, session_id, messages):
        """Save a session"""
    
    def get_session(self, session_id):
        """Get a session"""
```

## Slash Commands

The slash-command system shared with the CLI:

| Command | Description |
|------|------|
| `/new` | new conversation |
| `/reset` | reset the conversation |
| `/model [provider:model]` | switch the model |
| `/personality [name]` | set the personality |
| `/retry` | retry the last one |
| `/undo` | undo the last one |
| `/compress` | compress the context |
| `/usage` | check token usage |
| `/insights [days]` | usage insights |
| `/skills` | browse skills |
| `/stop` | interrupt the current work |
| `/status` | platform status |
| `/sethome` | set the home platform |
| `/handoff` | cross-platform session transfer (`gateway/run.py` `_handoff_watcher` / `_process_handoff`, polls state.db for pending sessions and rebinds them to the target platform) |

### Per-Platform Command Tiering

`gateway/slash_access.py` provides slash-command access control scoped by platform/chat type (`SlashAccessPolicy`):

- `allow_admin_from` — the list of admin user IDs allowed to run all registered slash commands
- `user_allowed_commands` — the allowlist of command names non-admin users may run (if unset, non-admins have no command privileges)
- group scope has its own `group_allow_admin_from` / `group_user_allowed_commands`
- if a scope does not set `allow_admin_from`, command tiering for that scope stays disabled (behavior unchanged); the operator must explicitly list at least one admin to enable it

## DM Pairing

Control who can converse with the bot via the `GATEWAY_ALLOWED_USERS` environment variable:

```bash
# allowed Telegram user IDs
GATEWAY_ALLOWED_USERS=telegram:123456789,discord:987654321
```

When an unauthorized user sends a message, the bot does not respond (silently ignores it).

## Media Handling

```
User sends an image/file
  ↓
platform adapter downloads it
  ↓
save to a temporary directory
  ↓
pass to the Agent (vision_analyze or file handling)
  ↓
the Agent response contains a MEDIA: path
  ↓
extract the local file
  ↓
send via the platform's native mechanism
```

## Deliverable Mode (Deliverable Artifacts)

The Gateway no longer only embeds images/videos inline; it intelligently routes by file type ("deliverable mode").

- **File partitioning**: `extract_local_files` (`gateway/platforms/base.py:2158`) identifies bare local file paths in the Agent's response text. The routing partition is at `gateway/platforms/base.py:3258-3333`:
  - **Inline send**: only images and videos (displayed inline where the platform supports it).
  - **Native upload**: PDFs, docx/xlsx/pptx, archives, audio, html, etc. all go through `send_document` and are sent as file attachments.
- **Supported document types**: `SUPPORTED_DOCUMENT_TYPES` is now a dict (`gateway/platforms/base.py:815-836`), mapping extensions to MIME types, including pdf/md/txt/csv/log/json/xml/yaml/yml/toml/ini/cfg/zip/docx/xlsx/pptx, and newly adding `.ts`, `.py`, `.sh` (all `text/plain`).
- **Kanban artifact delivery**: the `kanban_complete` tool adds an `artifacts` parameter (a list of file paths), and the Gateway uploads these artifacts to the user via `_deliver_kanban_artifacts` (`gateway/run.py`).

## Gateway Service Management

### Linux (systemd)

```ini
# ~/.config/systemd/user/hermes-gateway.service
[Unit]
Description=Hermes Agent Gateway
After=network-online.target

[Service]
ExecStart=/path/to/hermes gateway run
Restart=on-failure
RestartSec=10

[Install]
WantedBy=default.target
```

```bash
hermes gateway start    # start the service
hermes gateway stop     # stop the service
hermes gateway status   # check the status
```

Service unit: `hermes-gateway.service` or `hermes-gateway-<profile>.service`

### macOS (launchd)

```xml
<!-- ~/Library/LaunchAgents/com.nousresearch.hermes-gateway.plist -->
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.nousresearch.hermes-gateway</string>
    <key>ProgramArguments</key>
    <array>
        <string>/path/to/hermes</string>
        <string>gateway</string>
        <string>run</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
</dict>
</plist>
```

```bash
hermes gateway start    # start the launchd service
hermes gateway stop     # stop
hermes gateway status   # status
```

Label: `com.nousresearch.hermes-gateway`

## Auto-Restart on Update

The `hermes update` command automatically:
1. discovers all running gateway services
2. restarts the systemd/launchd services
3. stops manual processes running in non-service mode

### Per-platform Restart-Notification Opt-out (v2026.5+)

`PlatformConfig.gateway_restart_notification` (default `True`) covers **three lifecycle pings**:

1. **Pre-restart drain notification**: `⚠️ Gateway restarting — Your current task will be interrupted...`, sent to all active sessions + the home channel (`gateway/run.py:2462, 2500`)
2. **Restart-complete ping**: `♻ Gateway restarted`, sent to the chat that triggered `/restart` (`gateway/run.py:11406`)
3. **Startup ping**: `♻️ Gateway online`, sent to the home channel (`gateway/run.py:11465`)

Design motivation: **operator vs end-user surfaces**. A back-channel like Telegram reasonably keeps the pings; a Slack workspace shared with end users reads "Gateway restarting" as "the bot is broken", so the operator should be able to consistently disable all three kinds of noise:

```yaml
slack:
  gateway_restart_notification: false
```

## Platform-Specific Features

### Telegram
- supports groups and DMs
- group messages require an @mention to trigger
- voice message transcription
- sticker support
- topic/thread support
- **proxy support** (v0.10.0): the `TELEGRAM_PROXY` environment variable or `proxy_url` in `config.yaml`
- **link-preview control** (v0.10.0): `telegram.disable_link_preview` in `config.yaml` disables message link previews
- **clarify inline keyboard buttons** (#24199, v2026-05-15+): in gateway mode the clarify tool presents options via Telegram inline keyboard buttons. `gateway/run.py` now passes `clarify_callback` to the `AIAgent`; `tools/clarify_gateway.py` is the event-driven primitive (register/wait_for_response/resolve_gateway_clarify, per-session FIFO + `threading.Event` blocking). `gateway/platforms/base.py` provides an abstract `send_clarify` with a numbered-text fallback, so all adapters (Discord, Slack, WhatsApp, Signal, Matrix, etc.) work out of the box
- **native draft streaming** (Bot API 9.5+, v2026-05-10+): streams a draft for DM replies via `sendMessageDraft`, with a smooth animated preview as tokens arrive, replacing the old `editMessageText` polling path
- **in-place edit of status messages** (#30864 / PR #30141, commit `9acf949`, 2026-05-23+): lifecycle / compression / context-pressure status callbacks no longer append a new bubble each time. `gateway/platforms/telegram.py:1915-1946 send_or_update_status()` maintains a `{(chat_id, status_key) → message_id}` cache (`telegram.py:471-474 self._status_message_ids`), `send` on the first emission, `edit` on subsequent same-key emissions, and on an edit failure drops the cache and falls back to a fresh send. `gateway/run.py` takes this path in `_status_callback_sync` (when the adapter supports it), otherwise falling back to `adapter.send()`. +5 tests covering first send / edit / failure-fallback / cross key & chat isolation

### Discord
- supports servers and DMs
- requires an @mention or DM
- voice channel support
- Opus audio encoding
- Slash commands integration
- **role-based access control** (v0.10.0): the `DISCORD_ALLOWED_ROLES` environment variable, comma-separated Role IDs. It is OR-related with `DISCORD_ALLOWED_USERS`—a match on either user ID or role lets the user through; if neither is configured, everyone is allowed
- **channel_prompts** (v0.10.0): inject different system prompts per channel/topic, also extended to Telegram (group/forum topics), Slack, and Mattermost
- **@everyone and role-ping suppression**: `allowed_mentions` by default prevents the bot from triggering all-member notifications
- **arbitrary attachment reception**: the `allow_any_attachment` config option allows receiving attachments not in the allowlisted types (untyped file paths)
- **channel history backfill**: enabled by default, injecting recent channel history (per user + thread) into the shared session, avoiding a full scan of `channel.history()` on every hot path; controlled by `history_backfill` / `history_backfill_limit`
- **choices rendered as buttons**: in multi-choice mode (non-empty `choices`), each option is rendered as a Discord button
- **thread_require_mention**: the `thread_require_mention` config option requires messages within a thread to also @mention to trigger

### DingTalk
- Stream protocol connection
- **QR-code auth** (v0.10.0): `hermes_cli/dingtalk_auth.py` (292 lines) implements Device Flow—the terminal renders a QR code, the user scans it with DingTalk, and the AppKey/AppSecret are obtained automatically, with no need to manually create an app
- **require_mention + allowed_users access control** (v0.10.0): aligned with Telegram/Discord
- supports the dingtalk-stream 0.24+ SDK and oapi webhooks

### WeChat
- SILK-encoded voice replies (v0.10.0)
- media attachment extraction and sending
- native Markdown rendering
- CDN-allowlist SSRF protection (security fix)
- macOS SSL certificate fix

### WhatsApp
- requires the WhatsApp Bridge (Node.js)
- group messages require a prefix to trigger
- allowlist control
- **JID/LID alias cross-form stable pairing** (commit `52a368f`, 2026-05-23+): WhatsApp drifts a user identifier between two forms, `xxx@s.whatsapp.net` (JID) and `xxx@lid` (LID). `gateway/pairing.py:124-140 _user_id_aliases()` folds all aliases of the same user into one set, and `_user_ids_match()` decides equality via set intersection; the `approve_pair` and list/lookup paths (`pairing.py:377-378`) register both LID/JID forms into the `{platform}:{alias}` index via `expand_whatsapp_aliases`, so an approval does not become invalid just because the peer identifier changes form. +73 tests covering various cross-form scenarios

### Home Assistant
- smart-home event monitoring
- device control
- automation triggers

### Gateway Operational Enhancements (v0.10.0)
- **Agent cache LRU + idle-TTL eviction**: `_agent_cache` adds a cap and an idle timeout, preventing memory leaks in a long-running gateway
- **temporary agent shutdown**: a temporary agent is automatically shut down after a one-off task completes
- **WebSocket reconnect wait**: wait for the reconnect to complete before sending, avoiding lost messages

### v0.12.0+ Enhancements (2026-04-30 ~ 2026-05-13)

- **i18n internationalization** (c391684): `agent/i18n.py` introduces a lightweight i18n framework, with `locales/<lang>.yaml` for 16 languages (en, zh, ja, de, es, fr, tr, uk, af, ga, hu, it, ko, pt, ru, zh-hant). It covers only the **highest-impact** static user-facing strings (approval prompts, a few gateway slash-command replies, the restart-drain notification); agent output/logs/tool results stay in English. Language resolution order: the `lang=` parameter → the `HERMES_LANGUAGE` env → the `display.language` config → `"en"`.
- **i18n also covers the web dashboard** (landed together in PR #22914).
- **Telegram /topic (DM topic mode)** (d6615d8, d35efb9): in a DM, create a Hermes-managed pseudo-topic (forum topic) via `/topic <name>`, with each topic getting its own session. `/topic off` exits; `auth gate + screenshot debounce`, CASCADE deletion, a rename guard, and General-topic handling. See [[gateway-session-management]] for details.
- **Telegram native draft streaming** (4ed293b, Bot API 9.5+): streams output via `sendMessageDraft` rather than editing an existing message, avoiding the rate limits caused by repeated edits.
- **Telegram cadence tuning + adaptive fast-path** (ac95b8c): short replies take the fast lane, long replies take a smooth cadence, corresponding to `tests/.../adaptive text-batch tiers`.
- **Telegram edit overflow split-and-deliver** (bf1f409): an over-long edit is no longer silently truncated but split into multiple deliveries.
- **Telegram `clarify` inline keyboard** (29d7c24): maps the multiple options of the `clarify` tool to inline keyboard buttons, and a user tap fills them back in directly.
- **Telegram DM group allowlist** (1f71217): the DM mode also supports a group user allowlist, while preserving the pre-#17686 chat-ID-in-_USERS config.
- **QQBot guild ACL fix** (d69a0b2): guild messages and guild DMs also go through the ACL check, closing the allowlist bypass.
- **QQBot health fix cluster** (2026-05-23+, by Tencent team @walli):
  - `bbd77d1` — `_send_identify` adds the `INTERACTION` intent bit (`1<<26`); previously the `INTERACTION_CREATE` events triggered by approval-button clicks were never dispatched by the gateway at all; video/file attachment descriptions carry a local cached path, making it easy for the LLM to reference the file when sending it back
  - `a54f5af` — `gateway/platforms/qqbot/adapter.py` handles WS opcode 7 (Server Reconnect: close the WS to trigger a reconnect, keep the session and use Resume) and opcode 9 (Invalid Session: check the `d` field to decide resumability, clearing the session only when false); removes 4009 (a connection timeout is resumable and should not clear the session); extends the fatal close set to 4001/4002/4010-4014 (stops meaningless retries)
  - `0e7448d` — `_download_and_cache(original_name=...)` uses the original filename from the attachment metadata rather than the CDN hash name (previously filenames were of the form `qqdownload_...oadftnv5`)
  - `60b0a0e` — `_guess_ext_from_data` / `_looks_like_silk` change `data[:5/4]` to `data[:6]`; the original slice length was too short to match the 6-byte literal `#!SILK`, relying on the 9-byte `#!SILK_V3` and the 2-byte `0x02!` as fallbacks
- **Signal multi-device group message handling** (e713932): group messages delivered via the syncMessage path from a linked device are now handled correctly.
- **Weixin content-fingerprint deduplication** (7a8ee8b): duplicate webhook deliveries with identical content are skipped via a fingerprint.
- **WeCom AES key auto-padding** (8f4c0bf): the base64 AES key is auto-padded before decoding, accommodating upstream format differences.
- **gateway audio-routing centralization + FLAC support** (aa7bf32): all platforms share a unified audio-routing table (`gateway/platforms/base.py:_AUDIO_EXTS`), adding `.flac`; Telegram auto-falls-back to document for natively unsupported formats (`.wav`/`.flac`).
- **gateway multi-image send**: `send_multiple_images` uses native album/group APIs on Telegram, Discord, Slack, Mattermost, and Email (3de8e21); Signal also gets multi-image (04ea895).
- **stream-consumer thread-context preservation** (ff14666 + e164a9c): thread routing is no longer lost on message overflow / first-message send.
- **stream-retry diagnostics** (68e4464 + 126cbff): the drop log carries upstream + timing, making it easy to pinpoint which provider hiccupped; also folds the two-line drop status into one line to avoid noise.
- **gateway shutdown forensics** (cede612): non-blocking diagnostics, per-phase timing, stale-unit warnings.
- **gateway WSL interop PATH preservation** (8ab9f61): the systemd unit preserves the WSL interop PATH, avoiding `wsl.exe` being invisible.
- **gateway status version detection** (d90f73b): uses the git HEAD SHA as the basis for the stale-code check (replacing file mtime, CI-friendly).
- **gateway scoped-lock stale detection** (fb1f409, 653d304): when start_time is missing (macOS), it compares cmdline; when cmdline is unreadable, it falls back to the lock record's argv.
- **gateway kanban notification deduplication** (861ce7c, a96dd54): deduplicates blocked/gave_up states, rewinds on send exceptions, and delivers re-block notifications.
- **per-platform admin/user slash-command split** (a282434): admin commands and user commands are registered to separate menus.
- **per-platform reply_to_mode** (6b76ea4): Discord/Telegram read reply_to_mode from config.yaml rather than only from env.

### v2026.4.18+ Enhancements

- **WeCom QR-code auth**: the setup wizard (`hermes_cli/gateway.py:_setup_wecom`) scans a QR code via `gateway.platforms.wecom.qr_scan_for_bot_info` to obtain the bot credentials, with no manual configuration
- **plugin slash commands natively cross-platform**: a plugin command from `register_command()` is automatically exposed as a Discord native slash, a Telegram BotCommand, and a Slack `/hermes` subcommand, without re-implementing per platform
- **decision-type command hooks**: a `command:<name>` hook can return `{"decision": "deny"|"handled"|"rewrite"|"allow"}` to intercept before core processing
- **Slack reaction lifecycle**: the `SLACK_REACTIONS` environment variable toggles whether the bot adds reactions (emoji) when receiving/sending messages
- **Feishu @mention context preservation**: inbound messages preserve the @mention context
- **Feishu streaming-edit newline fix**: streaming output no longer prepends an extra blank line
- **Session state maintenance**: `hermes_state.py` adds `maybe_auto_prune_and_vacuum()`, executed idempotently at startup (recording the last run time across processes via the `state_meta` table). Prevents sessions and the FTS5 index from growing unbounded (one heavy user reported 384MB/982 sessions affecting performance, dropping to 43MB after prune + VACUUM)
- **MEDIA: tag extension**: supports auto-extraction of PDF, document, and archive extensions
- **global tunnel/proxy URL switch**: `security.allow_private_urls` / `HERMES_ALLOW_PRIVATE_URLS` allows resolving private IP ranges (198.18.0.0/15, 100.64.0.0/10), solving OpenWrt / TUN proxy (Clash/Mihomo/Sing-box) / enterprise VPN / Tailscale scenarios. Cloud metadata endpoints (169.254.169.254 etc.) are always blocked
- **platform hints**: `PLATFORM_HINTS` covers the system prompts for Matrix, Mattermost, and Feishu

### v2026.5.x Enhancements

#### New platform plugins (5 bundled)

SimpleX, LINE, Google Chat, and Microsoft Teams are all integrated as bundled plugins (`plugins/platforms/<name>/adapter.py` + `plugin.yaml`, registered via `ctx.register_platform()`), with zero changes to the core gateway code. There is also a core adapter `gateway/platforms/msgraph_webhook.py`. `PlatformEntry` now exposes the generic plugin hooks `env_enablement_fn` (inject environment variables on auto-enable) and `cron_deliver_env_var` (the home-channel target for cron `deliver=`).

#### Admin/user tiering of slash commands (`gateway/slash_access.py`)

The new module's `SlashAccessPolicy` dataclass distinguishes the slash commands admins and ordinary users can execute:

| Dimension | DM config key | Group config key |
|---|---|---|
| admin source | `allow_admin_from` | `group_allow_admin_from` |
| user-available commands | `user_allowed_commands` | `group_user_allowed_commands` |

`is_admin()` / `can_run()` make the decision, and `_ALWAYS_ALLOWED_FOR_USERS` is the fallback allowlist. The entry points are `policy_from_extra()` / `policy_for_source()`.

#### `/handoff` — Cross-Platform Session Transfer

The CLI marks the session `handoff_state='pending'` in `state.db`. `gateway/run.py`'s `_handoff_watcher()` (polls every 2 seconds) claims the pending-transfer record via `claim_handoff()`, and `_process_handoff()` calls the target platform adapter's `create_handoff_thread()` (Telegram overrides it to create a forum topic), delivers a transfer notification with `user_id="system:handoff"`, and finally marks it `completed`/`failed`. This lets a session "relay" from the CLI to a chat platform to continue.

#### i18n static-text localization (`agent/i18n.py`)

`t(key, lang, **kwargs)` + `get_language()`, with the catalog flattened and loaded from `locales/<lang>.yaml`. Currently **16 languages**: af, de, en, es, fr, ga, hu, it, ja, ko, pt, ru, tr, uk, zh, zh-hant. `display.language` configures static-message translation; both gateway commands and the web dashboard are localized.

#### Shutdown forensics (`gateway/shutdown_forensics.py`)

`snapshot_shutdown_context()` snapshots `/proc` within <10ms of receiving SIGTERM/SIGINT to identify the signal sender; `spawn_async_diagnostic()` non-blockingly outputs per-phase timing and stale-unit warnings; `check_systemd_timing_alignment()` checks whether the systemd timeout config is reasonable.

#### Automatic resume of interrupted sessions

After a gateway restart/crash, interrupted sessions are automatically resumed. The logic is in `gateway/session.py` (`mark_resume_pending()` / `clear_resume_pending()`, `resume_reason="restart_interrupted"`) and `gateway/run.py` (the `resume_pending` persistent flag + a freshness guard preventing a stale tool-tail from reviving an old task).

#### Channel allowlist

The `allowed_{chats,channels,rooms}` allowlist is extended to Telegram, Slack, Mattermost, Matrix, DingTalk, and LINE, with `gateway/config.py` mapping the YAML keys to environment variables (e.g., `SLACK_ALLOWED_CHANNELS`, `TELEGRAM_ALLOWED_CHATS`, `LINE_ALLOWED_{USERS,GROUPS,ROOMS}`).

#### Telegram Enhancements

- **native draft streaming**: `send_draft()` uses Bot API 9.5's `sendMessageDraft`, reusing `draft_id` for an animated preview, DM only.
- **clarify inline keyboard**: `send_clarify()` renders multi-choice clarifications as `InlineKeyboardMarkup` button callbacks (also reused for approval/update prompts).
- **guest mention mode**: under `TELEGRAM_GUEST_MODE`, non-allowlisted group members can only trigger the bot via an explicit @mention.
- **notification mode**: `notifications` is configured as `important`/`all`, sending intermediate-state pushes silently (`disable_notification=True`) unless `metadata["notify"]=True`.
- **group slash-command preservation** (`9451087`, 2026-05-24): slash commands observed in a group are no longer silently swallowed (`gateway/platforms/telegram.py:+6 lines` + 34 lines of new tests).

#### 2026-05-24 platform-detail fix cluster

- **Webhook routing fail-closed + Svix signature** (`bbf02c3`/`dbf73e9`/`15aa688`): see the section of the same name in `[[security-defense-system]]` — `gateway/platforms/webhook.py:383-395 + 690+` adds a Svix signature + returns 403 on a missing secret.
- **MSGraph Webhook enforces client_state** (`4ca77f1`, #30169): `msgraph_webhook.py:133-145` rejects `_client_state is None` on connect; `:316 _validate_client_state()` returns False when expected is None (previously True, equivalent to not configuring a secret and allowing everything through).
- **Feishu auth trio** (#30739/#30744/#30746 + `f378f00`): `gateway/platforms/feishu.py` echoes the URL verification token before the challenge + enforces the webhook secret + binds approval buttons to the chat.
- **QQBot approval-button session-owner authorization** (`3e78e35`, #30737): `qqbot/adapter.py:+54`.
- **Discord role-allowlist bypass removed** (`c3caca6`, #30742): `gateway/run.py:6329-6341` removes an early return.
- **DingTalk default allow-all removed** (`1f897b0`, #30743): `hermes_cli/gateway.py:_setup_dingtalk` no longer auto-writes `DINGTALK_ALLOW_ALL_USERS=true`.
- **DingTalk finalizes the streaming card before disconnecting** (`39b8d1d`): `gateway/platforms/dingtalk.py:+13` calls `_close_streaming_siblings` before `_http_client.aclose()`, preventing the AI Card from being stuck in the streaming state.
- **WeCom flush cancel-delivery race protection** (`5848174`): `gateway/platforms/wecom.py:619-628 _flush_text_batch` adds a `_pending_text_batch_tasks.get(key) is not current_task` synchronization check, closing the window where a message is silently dropped on a sleep/cancel overlap (+89 lines of tests).
- **WeCom-callback token-expiry auto-refresh** (`21db250`): on errcode 40001/42001, evict the cache + retry once with a new token (previously the token wasn't swapped until the TTL of 7200s).
- **Gateway debouncer + CodeQL log minimization** (`7abd627` + `1bed4e8`): `gateway/platforms/base.py:4-7` removes the `event.text[:60]` slice from the debounce debug log, changing it to `text_len=...`.
- **Plugin transform_llm_output streaming visibility**: see the "Streaming completion visibility" section in `[[interrupt-and-fault-tolerance]]` — `gateway/run.py:17680-17717` edits the already-streamed message in place when `_transformed=True` rather than sending a duplicate, avoiding invisible plugin modifications.

### Comparison with Other Agent Frameworks

| Feature | Hermes | OpenClaw | Claude |
|------|--------|----------|--------|
| Number of platforms | 23 (17 built-in + 6 plugin) | 14+ | 1 |
| Unified gateway | single process | supported | N/A |
| Session sharing | cross-platform | supported | N/A |
| Voice transcription | Telegram/Discord | supported | N/A |
| Group support | multi-platform | supported | N/A |
| Service management | systemd/launchd | supported | N/A |

## Gateway Proxy Mode (Thin Relay Mode, 2026-04-14)

Normally the Gateway and Agent run in the same process: the Gateway receives a message → directly calls `AIAgent.run_conversation()`. **Proxy mode** separates the two—the Gateway only does platform I/O (encryption, chunking, media), forwarding all Agent work to a remote Hermes API server.

### Typical Use

```
[Matrix/Discord/...]  ←→  [Gateway (Linux Docker, E2EE keys)]
                                    │ POST /v1/chat/completions (SSE)
                                    ↓
                              [Hermes API server (macOS host)]
                                    │
                                    ↓
                     local files, memory, skills, unified session store
```

**The problem it solves**: you want to use Matrix E2EE, but E2EE requires persistent encryption keys, which is more stable running inside Docker; meanwhile the agent itself wants to run on the macOS host to access local files/skills/memory. Originally you had to choose one or the other; proxy mode chains them together.

### How to Enable

```yaml
# ~/.hermes/config.yaml — config takes priority
gateway:
  proxy_url: "http://host.docker.internal:8080"
```

Or environment variables (Docker-friendly, no need to mount a config):

```bash
GATEWAY_PROXY_URL=http://host.docker.internal:8080
GATEWAY_PROXY_KEY=<matches upstream API_SERVER_KEY>
```

### Implementation Location

Starting at `gateway/run.py:7709`:
- `_get_proxy_url()` — checks the env var first, then config.yaml
- `_run_agent_via_proxy()` — HTTP + SSE streaming forwarding, parsing the streaming response
- `_run_agent()` — when a proxy_url is detected, takes the proxy path, otherwise takes the local agent
- `GatewayStreamConsumer` works as usual; streaming chunking is still done on the Gateway side

### Key Features

| Mechanism | Description |
|---|---|
| `X-Hermes-Session-Id` header | carries the session id to ensure session continuity across requests |
| `GATEWAY_PROXY_KEY` | matches the remote `API_SERVER_KEY`, uses Bearer auth |
| SSE streaming | the response comes in chunks, and the Gateway streams them to the platform |
| error compatibility | the returned result dict has the same structure as the local agent, and the session store records as usual |
| platform-agnostic | not just Matrix; any platform adapter can use proxy mode |

### Call Chain

```
User sends a message on Matrix
    ↓ E2EE decrypt (Gateway side)
gateway.process_event()
    ↓
_run_agent() → detects a proxy_url
    ↓
_run_agent_via_proxy():
    POST {proxy_url}/v1/chat/completions
      + X-Hermes-Session-Id: <sid>
      + Authorization: Bearer <GATEWAY_PROXY_KEY>
      + body: { messages: [...], stream: true }
    ↓ SSE stream arrives
    forward chunk by chunk to the platform via GatewayStreamConsumer
    ↓ E2EE encrypt (Gateway side)
sent back to the user
```

## Telegram DM Topic Delivery (2026-05-26, 6-commit cluster)

Involves 6 commits (baseline commit `415be5539`, follow-ups `96c71d8c4` / `dcd504cea` / `c394e7919` / `5b1c75d66` / `27df4b388`). **Problem domain**: Telegram has both forum topics inside a group/channel (thread_id > 0, chat_id < 0) and topics inside a **DM** (chat_id > 0). The generic `DeliveryRouter.send()` path stuffs `thread_id` into the metadata, which works smoothly for group topics, but **passing it directly to a DM forum topic fails the Telegram API instead**.

**Core fix (`gateway/delivery.py` commit `415be5539`)**:

```python
def _looks_like_telegram_private_chat_id(chat_id: Optional[str]) -> bool:
    if chat_id is None:
        return False
    try:
        return int(chat_id) > 0
    except (TypeError, ValueError):
        return False
```

When `DeliveryRouter.send()` detects `target.platform == Platform.TELEGRAM and _looks_like_telegram_private_chat_id(target.chat_id)`, it **does not stuff `thread_id` into the generic send metadata** — the DM topic takes an adapter-level direct route rather than generic thread_id forwarding.

**5 follow-ups along the lifecycle**:

| Commit | Behavior |
|--------|------|
| `96c71d8c4` requires anchor | DM topic delivery must by default have a `reply_to` anchor (to prevent spamming threads) |
| `dcd504cea` auto-create | on first use, if the DM topic does not exist → the adapter auto `forum_topic_create` |
| `c394e7919` refresh stale thread | after the thread_id expires on Telegram's side, auto re-fetch + cache invalidation |
| `5b1c75d66` refactor | simplifies the refresh helper |
| `27df4b388` exempt anchor-required | a DM topic send with `reply_to_mode=off` is not subject to the anchor-required constraint (a manual exempt path) |

## Telegram Table Row-Group Spacing Tightened (2026-05-26, fix)

`9d10c45e3 fix(telegram): tighten table row-group spacing and drop redundant first bullet`: the GFM → Telegram-row-group rewriter previously used `"\n\n".join(rendered_rows)`, which on mobile blew multi-column lists up into one paragraph per bullet; additionally, when a table had no row-label column, the row heading appeared twice (standalone bold + first bullet).

Fix: within a row-group, heading-to-bullets uses a single `\n`, with a blank line between row-groups; when a table has no row-label, skip the first bullet whose value == heading.

## WeCom Callback defusedxml + Lazy Dep (2026-05-26, harden)

`gateway/platforms/wecom_callback.py:20-24` (commit `5744b1757`): replaces `from xml.etree import ElementTree as ET` with `import defusedxml.ElementTree as ET`. The WeCom callback request body is **pre-auth untrusted**, and defusedxml blocks entity-expansion / billion-laughs / XXE DoS. The response-building XML in `wecom_crypto.py` is unchanged (it does not parse from untrusted input).

Follow-up `31c8d5ff5`: wraps the defusedxml import in try/except (the same compat pattern as `aiohttp` / `httpx`), setting a `DEFUSEDXML_AVAILABLE` flag; `check_wecom_callback_requirements()` checks the flag, logging what is actually missing + skipping the adapter when the dep is missing (no more a hard-import crash); `pyproject.toml` adds a `[wecom] extra` with `defusedxml==0.7.1`; `tools/lazy_deps.py` registers it to trigger the lazy install prompt.

## 2026-05-27 wave — Telegram multi-fix + API Server CRUD + Signal/Slack/Google Chat minor fixes

### Telegram follow-up wave

On top of the 2026-05-26 DM topic 6-pack, multiple more fixes are layered:

| Commit | Behavior |
|--------|------|
| `9acf949` | **feat: edit status messages in place instead of appending (#30864)** — in-place edit of status messages |
| `1ac8deb` | **feat(gateway): stream Telegram edits safely** — safely edit the same message with streaming chunks |
| `0325e18` | **fix(gateway): keep Telegram heartbeat + interim commentary on; edit heartbeat in place (#33187)** |
| `95a0955` | **fix(gateway): restore Telegram DM topic thread_id after session split (#27166)** |
| `3ec28f3` | **fix(telegram): preserve topic metadata on overflow edits** |
| `b38140e` | **fix(gateway): allow chat-scoped telegram auth without sender user_id** |
| `d81b888` | **fix(telegram): report cron topic fallback** |
| `16d8e44` | **fix(telegram): add DM topic typing fallback when message_thread_id rejected** |
| `aef297a` | **fix(telegram): skip send_chat_action for DM topic reply-fallback lanes** |
| `b323957` | **fix(telegram): preserve DM topic routing via reply fallback** |
| `ae005ec` | **fix(send_message): map Telegram General topic id to None for forum groups (#22423)** |
| `60f84c6` | **gateway: quiet Telegram operational chatter** |
| `efa9525` | **fix: ignore Telegram start pings** |
| `8807b1c` | **fix(gateway): hide telegram compaction status noise** |
| `9d789f3` | **feat: add disable_topic_auto_rename gateway flag** |
| `ad2531b` | **feat: skip-STT audio path + 2GB cap via local Bot API server** |
| `a724c3b` | **feat: pin incoming user message for duration of agent turn** |
| `c931dad` | **feat: ignore_root_dm with system command lobby** |
| `b1acf80` | **feat: support quick-command-only menus** |

### API Server CRUD (OpenAI-compatible gateway enhancements)

`gateway/platforms/api_server.py` is substantially extended (commit `f7527b0` +476 lines + #33016):

- **Session control**: new endpoints let external clients CRUD sessions (prerequisite: API_SERVER_KEY Bearer)
- **`GET /v1/skills`** (#33016) — list installed skills (name/description/category)
- **`GET /v1/toolsets`** (#33016) — list the `api_server` platform's resolved toolsets + the expanded tool names
- all protected by the `API_SERVER_KEY` Bearer scheme
- `/v1/capabilities` advertises the two new capabilities `skills_api` + `toolsets_api` (`9622326`)
- the session chat API supports media input (`464b51d`)

> Scenario solved: previously external clients could only start the dashboard web server, or list skills by having the model do it via chat — now it is deterministic, with no model cost.

### Signal / Google Chat / Slack minor fixes

- `7f40767` **feat(signal): add `require_mention` filter for group chats**
- `c386400` **fix(security): honor relay-declared sender_type in Google Chat adapter to prevent BOT filter bypass**
- `8578f89` **test(google-chat): cover relay-declared sender_type honoring**
- `24d3216` **fix(slack): enable writable app home DMs in manifest**

### Voice-mode containerized audio bridge

- `bde487c` **fix(voice): honor `PULSE_SERVER`/`PIPEWIRE_REMOTE` inside Docker (#21203)**
- `30dd554` **fix(voice_mode): generalize container phrasing and use `$XDG_RUNTIME_DIR`**

### Gateway/SQLite miscellany

- `dbafa08` **fix(cron): avoid delivery origin as sender identity**
- `e572737` **Fix cron dashboard rendering for partial jobs** + `e407376` partial job records normalize + `96dc272` getJobState helper
- `2a7047c` **fix(sqlite): fall back to `journal_mode=DELETE` on NFS/SMB/FUSE (#22043)** — when sessions.db runs on a network share where WAL is unavailable, it auto-downgrades
- `78b0008` **fix(gateway): also catch restart TimeoutExpired; friendly message** + `dccf1fb` cap adapter disconnect during stop

## v0.15.1 Maintenance-Window Increment (2026-05-31, hermes `eb3cf9750`)

### Telegram DM topic routing double fix

#### 1. Synthetic notifications preserve DM topic metadata (`4259bab7d`)

`gateway/run.py` changes +109 / -25 lines + `tests/gateway/test_restart_notification.py` +29 / -3 + `test_update_command.py` +6 / -2:

- restart / update / other gateway-originated "system notification" messages originally carried only a `(chat_id, thread_id)` tuple, **losing the DM topic metadata** (topic name / topic root flag).
- after the fix, when building the synthetic envelope, the **DM topic fields of the source envelope are fully copied**, keeping reply-to-mode / topic-anchor consistent.

#### 2. `_get_dm_topic_info` resolved on the class (HEAD `eb3cf9750`)

- `gateway/run.py:12897 get_info = getattr(type(adapter), "_get_dm_topic_info", None)`
- the original instance-level `getattr(adapter, "_get_dm_topic_info")` gave false positives under a `MagicMock` test fixture: the mock auto-generates any attribute → a truthy callable, so any fixture with a non-dm `chat_type` + thread_id wrongly took the DM topic path.
- changed to look for the method **only on the class** (`type(adapter).__dict__` or `getattr(type(adapter), ...)`), so the mock auto-attribute no longer applies.

#### 3. Supporting pipeline

- `gateway/run.py:14232,14251 _is_telegram_dm_topic_target` decides the routing
- `gateway/platforms/telegram.py:1292 _persist_dm_topic_thread_id` + `:1318` persistence / `:1469` auto-refresh of a stale thread

### WhatsApp / WeChat text debounce batching (`b0ce47daa` + `cddb7283d`)

- WhatsApp / WeChat (Weixin / iLink) clients do not bundle messages; a forward or a multi-line copy-paste is split into multiple separate webhook deliveries, and the agent is triggered once per delivery.
- A new **text debounce batching** is added: consecutive texts arriving within a configurable N ms window are merged into a single turn.
- The config key is placed under `config.yaml`, per-platform; `cddb7283d` fixes the PR's config-path typo.

### `/stop` across participants (`1044d9f25`, #35959)

In per-user thread mode (`thread_sessions_per_user=True`), each participant's session key is `...:{thread_id}:{user_id}`. When one user `/stop`s a run started by another participant, the caller's own key has nothing → returns "no active task to stop". Fix: search the active runs of all participants within the thread scope.

### Self-instruction loop defense (`5cd6c1717` + `bd72d333d`, #30719)

A three-layer defense against the SIGTERM-respawn loop (produced when the agent schedules its own gateway restart interacting with launchd/systemd KeepAlive):

1. **`_HERMES_GATEWAY=1` env var** (set when the gateway starts): `hermes_cli/gateway.py:5427` stop / `:5512` restart refuse when they see this marker.
2. **cron regex tightened** (`bd72d333d`): no longer treats `hermes restart` as a legitimate user cron route.
3. Subcommand dispatch loop-back prevention.

### Nested `gateway.platforms` config-block merging (`44f3e5186` + `6d2727ef1` + `0bfe19ba1`)

- A nested block `gateway:` → `platforms:` under `config.yaml` was originally not seen by the adapter config hook (only the top-level `platforms:` was used).
- Three commits fix it: merge the nested block + run the hook for nested-only platforms + Discord `allow_from` explicit → env var mapping.

### Watcher recovery and LRU cache hardening

#### Watcher batches of 100 + atomic detach (`32899279a` + `0036c7292`)

- `gateway/run.py:4481-4490` watcher recovery rewrite:
  - atomically detach the current batch: reassign a new list rather than `clear()`, avoiding swallowing concurrent appends
  - `await asyncio.sleep(0)` every 100 to yield the event loop (avoiding O(n²) blocking on thousands of watchers)
- `0036c7292`: plugin/bundle error logs `debug` → `warning`; watcher recovery O(n²) fix.

#### LRU cache capping (`3c21fed09` + `e8cacb57d`)

- BlueBubbles `_guid_cache` LRU cap
- Feishu `_message_text_cache` LRU cap

### Telegram httpx pool-timeout retry (`dc4de1437`, #35664)

Under high concurrency, httpx pool exhaustion → no longer silently drops messages, retrying instead.

### Other

- **send_message recognizes email targets** (`d3724c0be` + `bfc4a2603`) — an RFC5322-compliant string is treated as an explicit target rather than being forced through EMAIL_HOME. The error message points to `EMAIL_HOME_ADDRESS`.
- **google-workspace Gmail header case-insensitive** (`8bd00607d`)
- **silence-narration messages pre-send interception** (`45bc65abb`) — `*(silent)*` / `_silent_` / a lone `.` / `...` / `silent` / a mute emoji; bot-to-bot loop-back prevention.
- **`fix(gateway): never auto-pause platforms on transient network/DNS failures`** (`45465b0d5`, #35387)
- **`fix(gateway): recover model on post-interrupt turn; gate fallback status`** (`2b16b756a`, #35381)
- **MEDIA tag regex supports Windows absolute paths** (`51d165a8e` + `1b955450e` + `20d073fd0`, #34632) — `(?:~/|/)` was originally Unix-form only; extended to the `[A-Za-z]:\\` Windows drive letter.
- **Dashboard chat WS allows insecure public binding** (`e8076c1eb` + `234ac0093`) — with an explicit `--host <non-loopback> --insecure`, non-loopback WS peers are allowed.
- **Honcho self-hosted setup paths hardened** (`827ce602d`)

### Security: Media-delivery path neutralization

A four-layer defense chain (see [[security-defense-system]] for details):

- `9b78f411c` (#35584/#35684) — the mutation-verifier footer backtick-wraps all paths, preventing `extract_local_files()` from mistakenly auto-uploading a write-rejected `config.yaml` path as a file attachment.
- `4ec0adebe` — `gateway/platforms/base.py` adds a `config.yaml` denylist in `validate_media_delivery_path` (belt-and-suspenders).
- `bdfba4524` — system-tips text no longer auto-uploads a local file it happens to contain.
- `02d1da49d` — `gateway/platforms/base.py:18-26` blocks the entire Hermes root config directory (`~/.hermes/`) from media delivery, +39 lines of tests.

---

## 2026-06-02 increment — structured stream-event protocol + per-platform defaults + media-cache primitive

### Structured stream-event protocol (#37250, `787936d1`)

8 files **+740 / -29**. Formally decouples the "content" and "rendering" layers of streaming presentation: the agent side emits typed events (what happened), and the adapter side has render hooks (how to deliver). **Purely presentational**: nothing is persisted to the conversation history — **does not break prompt cache / message-flow invariants**.

#### New module `gateway/stream_events.py` (171 lines / 7 frozen dataclasses)

| Line | Class | Fields |
|---|---|---|
| `:44` | `MessageChunk` | text |
| `:56` | `MessageStop` | final: bool |
| `:72` | `Commentary` | text (interim) |
| `:85` | `ToolCallChunk` | tool_name / args / preview |
| `:104` | `ToolCallFinished` | — |
| `:122` | `LongToolHint` | — |
| `:135` | `GatewayNotice` | — |

#### New module `gateway/stream_dispatch.py` (132 lines)

```python
# excerpt from :40-129
class GatewayEventDispatcher:
    def __init__(self, adapter, sink, enqueue_tool_line, tool_mode,
                 preview_max_len, on_long_tool, on_notice): ...

    def dispatch(self, event):                          # :88-129
        if isinstance(event, MessageChunk):
            self.adapter.render_message_event(event, self.sink)
        elif isinstance(event, MessageStop):
            self.adapter.render_message_event(event, self.sink)
        elif isinstance(event, ToolCallChunk):
            line = self.adapter.format_tool_event(
                event, mode=self.tool_mode, preview_max_len=self.preview_max_len
            )
            if line is not None:                        # None = the adapter swallows the event
                self.enqueue_tool_line(line)
        # ... mode filtering "all" / "new" / "verbose" / "off"
```

#### Three new hooks (`gateway/platforms/base.py`)

| Line | Method | Default behavior |
|---|---|---|
| `:1873` | `supports_draft_streaming()` | `False` — only adapters that actively override it have native draft (currently only Telegram) |
| `:1934` | `render_message_event(event, sink)` | MessageChunk → `on_delta`, MessageStop → `on_segment_break`, Commentary → `on_commentary` |
| `:1955` | `format_tool_event(event, mode, preview_max_len)` | returns emoji + tool name + args preview, or `None` = **swallow the event** (plain-text platforms filter out tool chrome) |

#### Telegram MarkdownV2 alignment (`gateway/platforms/telegram.py`)

```python
# excerpt from :2498-2542
async def send_draft(self, chat_id, draft_id, content, metadata):
    formatted = self.format_message(content)
    try:
        return await self._bot.send_message(
            chat_id, formatted, parse_mode=ParseMode.MARKDOWN_V2,
            ...
        )
    except BadRequest:                                  # MarkdownV2 parse failure
        return await self._bot.send_message(            # fall back to plain text
            chat_id, content, ...
        )
```

— **goodbye to the "raw text → rich text" jump between the draft streaming animation and the final sendMessage**.

#### Config (`gateway/config.py`)

`streaming.transport` defaults from empty → `"auto"`: adapters with `supports_draft_streaming() == True` automatically take native draft, while others keep edit mode (**globally safe**).

#### Tests

- `tests/gateway/test_stream_events.py` **+182**
- `tests/gateway/test_telegram_send_draft_format.py` **+114**

### Per-platform streaming defaults (#37303, `195c4d2a`)

`hermes_cli/config.py:1355-1368` — no longer "one global switch does everything"; defaults are chosen per platform characteristics:

```python
# excerpt from :1365-1368
"platforms": {
    "telegram": {"streaming": True},      # native sendMessageDraft is smooth → on by default
    "discord":  {"streaming": False},     # repeated editMessage flickers → off by default
},
```

**Deep-merge contract** (per the comments at `:1360-1364`):
- a user's **explicit** setting of `display.platforms.discord.streaming: true` beats the default
- the global `streaming.enabled` master gate still `gate-all`s
- per-platform flags take effect only after streaming is on

**Does not bump `_config_version`** — deep-merge "fills in the blanks" for old installs, **no migration needed**.

**Dashboard automatically exposes the toggle**: the web settings schema is generated from `DEFAULT_CONFIG`, so `display.platforms.telegram.streaming` / `.discord.streaming` are automatically exposed as boolean toggles — **zero frontend changes**.

Test: `tests/hermes_cli/test_per_platform_streaming_defaults.py +65`.

Companion `d78d77e4 feat(config): surface gateway streaming block in DEFAULT_CONFIG (#37285)` — also stuffs the whole gateway streaming block into DEFAULT_CONFIG so the dashboard can edit it too.

### Platform-agnostic media-cache primitive (`f768e75e` + `fa3b06b0`)

`gateway/platforms/base.py:1313-1366 cache_media_bytes(data, filename, mime_type, default_kind)` — **reusable by any adapter**:

```python
# excerpt from :1313-1366
def cache_media_bytes(data, filename, mime_type, default_kind):
    ext = _resolve_extension(filename, mime_type)
    safe_name = _sanitize_filename(filename)
    if is_image(ext): return cache_image(data, safe_name)
    if is_video(ext): return cache_video(data, safe_name)
    if is_audio(ext): return cache_audio(data, safe_name)
    return cache_document(data, safe_name, kind=default_kind)
    # returns a CachedMedia with a sandbox-translated agent-visible path
    # (to_agent_visible_cache_path prevents leaking paths with spaces)
```

**Telegram wires it in** (`gateway/platforms/telegram.py`): the observed-group path does size-gate → download → `cache_media_bytes()` → annotate; the `_media_message_type()` helper merges the addressed-media type ladder.

**Benefit**: any adapter (Discord/Slack/Signal/…) can reuse it directly — **write the fallback once for all platforms**.

### Extract-stripped tool-response recovery + final-delivery convergence (#29346, `a1f76ba7` + `8bf498c2`)

| Line | Change |
|---|---|
| `:1748-1761 _strip_media_directives(text)` | new helper, strips `[[audio_as_voice]]` / `[[as_document]]` / `MEDIA:<path>` |
| `:4082-4083 _response_pre_extract = response` | **snapshot** before extract_media/extract_images/extract_local_files |
| `:4114-4126` | after extraction, **empty text + no attachments** → recover from the post-`extract_media` body (MEDIA already stripped the spaced path) |
| `:4120-4125 response_delivery_recovered` | WARNING includes the pre-extract size + the target chat_id |
| `:4179-4200` | text exists + not `_tts_caption_delivered` → send; mark the final response as a notification delivery |
| `:4333 response_delivery_dropped` | **ERROR**: the response is non-empty but nothing was sent — loudly guard the invariant |

Test `tests/gateway/test_tool_response_drop_recovery.py +258`.

### Weixin `asyncio.wait_for` replacing aiohttp ClientTimeout (`56666901` + `765790a2`)

`gateway/platforms/weixin.py:370-414` — `_api_post` / `_api_get` switch to `asyncio.wait_for(_do(), timeout=timeout_ms/1000)`, fixing the `"context manager should be used inside a task"` error where aiohttp could not find a running task in the cron `run_coroutine_threadsafe()` context. The comments at `:405-407` nail down the scenario. `_get_updates()` + `_do_upload/_download()` were already in `wait_for` mode and are now unified.

Test `tests/gateway/test_weixin.py +145`.

### Gateway miscellany

- `f7a3509b fix(gateway): honor WECOM_ALLOWED_USERS in env-only WeCom DM allowlist` — `wecom.py:165-171` adds an `os.getenv("WECOM_ALLOWED_USERS", "")` fallback branch
- `0cd5867b fix(whatsapp): honor dm_policy and group_policy open at the gateway`
- `eee32cdd fix(gateway): fall back to in-process heartbeat when s6 sleep is missing (#36208)` — `hermes_cli/gateway.py +59` + `tests/hermes_cli/test_gateway_s6_dispatch.py +143 / -34`
- `b14e15c48 fix(gateway): clean service restart notifications` — 9 files **+378 / -34** (`gateway/run.py +198` + `gateway/platforms/telegram.py +6` + 2 new tests)
- `05022066 feat(bluebubbles): support group mention gating` — `gateway/config.py +16` + `gateway/platforms/bluebubbles.py +97` + 132 tests

See [[2026-06-02-update#5-gateway-结构化-stream-event-协议]] / [[2026-06-02-update#6-per-platform-streaming-默认值]] / [[2026-06-02-update#16-telegram-observed-media--reusable-primitive]] / [[2026-06-02-update#17-gateway-extract-strip-recover]] for details.

---

## Related Pages

- [[gateway-session-management]] — gateway session-management architecture
- [[cron-scheduling]] — the Cron scheduler is driven by the gateway
- [[hook-system-architecture]] — the gateway event-hook system
- [[security-defense-system]] — Webhook hardening, the Gateway platform approval-authorization chain, WeCom callback defusedxml, API server key placeholder
- [[dashboard-auth-oauth-gate]] — the Dashboard auth standalone gate (complementary to the api_server Bearer scheme)

## Related Files

- `gateway/run.py` — the main loop and message dispatch
- `gateway/session.py` — SessionStore
- `gateway/platforms/base.py` — the platform base class (`extract_local_files`, `SUPPORTED_DOCUMENT_TYPES`, `send_document`, **NEW 2026-06-02** the `cache_media_bytes` platform-agnostic media-cache primitive + the three stream-event render hooks `supports_draft_streaming`/`render_message_event`/`format_tool_event`)
- `gateway/stream_events.py` — **NEW 2026-06-02** 7 frozen dataclasses (MessageChunk/MessageStop/Commentary/ToolCallChunk/ToolCallFinished/LongToolHint/GatewayNotice), 171 lines
- `gateway/stream_dispatch.py` — **NEW 2026-06-02** `GatewayEventDispatcher` routes typed events to adapter render hooks, 132 lines
- `gateway/delivery.py` — message delivery (including the 2026-05-26 `_looks_like_telegram_private_chat_id` DM topic direct-send branch)
- `gateway/config.py` — gateway config
- `gateway/platforms/` — the platform adapters directory
- `gateway/platforms/api_server.py` — **2026-05-27** Session CRUD + GET /v1/skills + /v1/toolsets (+476 lines)
- `gateway/platforms/wecom_callback.py:20-24` — **NEW 2026-05-26** defusedxml + the `DEFUSEDXML_AVAILABLE` flag
- `hermes_cli/gateway.py` — Gateway CLI commands
</content>
