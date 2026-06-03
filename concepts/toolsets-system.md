---
title: Toolsets System
created: 2026-04-07
updated: 2026-05-18
type: concept
tags: [toolset, tool, tool-registry, architecture]
sources: [hermes-agent source analysis 2026-04-07]
---

# Toolsets System

## Overview

Toolsets is the Hermes Agent's **tool grouping system**, which allows tools to be combined into meaningful sets and enables different toolsets for different scenarios/platforms.

## Core Design

```python
# toolsets.py
_HERMES_CORE_TOOLS = [
    # Web
    "web_search", "web_extract",
    # X (Twitter) search
    "x_search",
    # Video generation
    "video_generate",
    # Terminal + process management
    "terminal", "process",
    # File manipulation
    "read_file", "write_file", "patch", "search_files",
    # Vision + image generation
    "vision_analyze", "image_generate",
    # Skills
    "skills_list", "skill_view", "skill_manage",
    # Browser automation
    "browser_navigate", "browser_snapshot", "browser_click",
    "browser_type", "browser_scroll", "browser_back",
    "browser_press", "browser_get_images",
    "browser_vision", "browser_console",
    # Text-to-speech
    "text_to_speech",
    # Planning & memory
    "todo", "memory",
    # Session history search
    "session_search",
    # Clarifying questions
    "clarify",
    # Code execution + delegation
    "execute_code", "delegate_task",
    # Cronjob management
    "cronjob",
    # Cross-platform messaging
    "send_message",
    # Home Assistant
    "ha_list_entities", "ha_get_state", "ha_list_services", "ha_call_service",
]
```

## Toolset Definitions

```python
TOOLSETS = {
    # Base toolset
    "web": {
        "description": "Web research and content extraction tools",
        "tools": ["web_search", "web_extract"],
        "includes": []  # does not include other toolsets
    },

    # X (Twitter) search toolset (enabled when xAI credentials are available)
    "x_search": {
        "description": "x_search Responses tool",
        "tools": ["x_search"],
        "includes": []
    },

    # Video generation toolset
    "video_gen": {
        "description": "Video generation tools",
        "tools": ["video_generate"],
        "includes": []
    },
    
    # Composite toolset
    "debugging": {
        "description": "Debugging and troubleshooting toolkit",
        "tools": ["terminal", "process"],
        "includes": ["web", "file"]  # compose other toolsets
    },
    
    # Platform-specific toolset
    "hermes-telegram": {
        "description": "Telegram bot toolset",
        "tools": _HERMES_CORE_TOOLS,  # use the core tool list
        "includes": []
    },

    # Video understanding (new in v0.12.0; opt-in, not in the default toolset)
    "video": {
        "description": "Video analysis and understanding tools (opt-in, not in default toolset)",
        "tools": ["video_analyze"],
        "includes": [],
    },
    
    "hermes-acp": {
        "description": "Editor integration (VS Code, Zed, JetBrains)",
        "tools": [...],  # coding-only, no messaging/audio/clarify
        "includes": []
    },
    
    "hermes-api-server": {
        "description": "OpenAI-compatible API server",
        "tools": [...],  # full toolset, no interactive UI tools
        "includes": []
    },
    
    # Note: "all" is not an entry in TOOLSETS
    # It is handled as a special case in resolve_toolset()
    # if name in {"all", "*"}: ...
}
```

## Recursive Resolution

```python
def resolve_toolset(name: str, visited: Set[str] = None) -> List[str]:
    """Recursively resolve toolsets, handling composite dependencies"""
    
    # Special aliases: all or *
    if name in {"all", "*"}:
        all_tools = set()
        for toolset_name in get_toolset_names():
            resolved = resolve_toolset(toolset_name, visited.copy())
            all_tools.update(resolved)
        return list(all_tools)
    
    # Cycle detection
    if name in visited:
        return []  # return silently
    
    visited.add(name)
    toolset = TOOLSETS.get(name)
    
    # Collect direct tools
    tools = set(toolset.get("tools", []))
    
    # Recursively resolve included toolsets
    for included_name in toolset.get("includes", []):
        included_tools = resolve_toolset(included_name, visited)
        tools.update(included_tools)
    
    return list(tools)
```

## Platform Toolsets

| Toolset | Platform | Characteristics |
|--------|------|------|
| `hermes-cli` | Terminal CLI | Full toolset |
| `hermes-telegram` | Telegram | Full toolset |
| `hermes-discord` | Discord | Full toolset |
| `hermes-whatsapp` | WhatsApp | Full toolset |
| `hermes-slack` | Slack | Full toolset |
| `hermes-signal` | Signal | Full toolset |
| `hermes-homeassistant` | Home Assistant | Smart home control |
| `hermes-email` | Email (IMAP/SMTP) | Email interaction |
| `hermes-sms` | SMS (Twilio) | SMS, character-limited |
| `hermes-mattermost` | Mattermost | Self-hosted team messaging |
| `hermes-matrix` | Matrix | Decentralized encrypted messaging |
| `hermes-dingtalk` | DingTalk | Enterprise messaging |
| `hermes-feishu` | Feishu/Lark | Enterprise messaging |
| `hermes-wecom` | WeCom | WeCom messaging |
| `hermes-wecom-callback` | WeCom callback | WeCom callback channel |
| `hermes-webhook` | Webhook | Receive external events |
| `hermes-acp` | Editor integration | Coding-only |
| `hermes-api-server` | HTTP API | Access via HTTP |
| `hermes-cron` | Cron scheduling | Scheduled task triggering |
| `hermes-bluebubbles` | BlueBubbles (iMessage) | iMessage bridge |
| `hermes-weixin` | WeChat | WeChat messaging |
| `hermes-qqbot` | QQ bot | QQ messaging |
| `hermes-yuanbao` | Tencent Yuanbao | Yuanbao integration |
| `hermes-gateway` | Gateway | Gateway runtime |

> Note: `toolsets.py` defines a total of 24 toolsets with the `hermes-*` prefix (all 24 rows in the table above). Of these, `hermes-cli` / `hermes-acp` / `hermes-api-server` / `hermes-gateway` are runtime entry-point toolsets, while the rest are messaging-platform toolsets.

## Plugin Extensions

Toolsets support dynamic registration via plugins:

```python
def _get_plugin_toolset_names() -> Set[str]:
    """Return toolset names registered by plugins"""
    from tools.registry import registry
    return {
        entry.toolset
        for entry in registry._tools.values()
        if entry.toolset not in TOOLSETS
    }
```

## Tool Registry

```python
# tools/registry.py
class ToolRegistry:
    def register(self, name, toolset, schema, handler, ...):
        """Register a tool into the central registry (toolset parameter required)"""
    
    def get_schema(self, name):
        """Get a tool's schema definition"""
    
    def get_all_tool_names(self):
        """Get all registered tool names"""
```

Each tool file registers automatically at import time:

```python
# tools/terminal_tool.py
from tools.registry import registry

registry.register(
    name="terminal",
    toolset="terminal",
    schema=TERMINAL_SCHEMA,
    handler=terminal_handler,
    ...
)
```

## Enabling/Disabling Tools

Managed via the `hermes tools` command or configuration:

```yaml
# ~/.hermes/config.yaml
tools:
  disabled:
    telegram: ["image_generate"]
    discord: ["text_to_speech"]
```

## File Dependency Chain

```
tools/registry.py  (no dependencies — imported by all tool files)
       ↑
tools/*.py  (each calls registry.register() at import time)
       ↑
model_tools.py  (imports tools/registry + triggers tool discovery)
       ↑
run_agent.py, cli.py, batch_runner.py
```

## Credential-based auto-enabling of the x_search toolset

The `x_search` (X/Twitter search) toolset is disabled by default, but is **automatically enabled** when xAI credentials are detected.

- **Decision logic**: `_xai_credentials_present()` in `hermes_cli/tools_config.py` is a **side-effect-free** local check — it only checks whether an xAI OAuth token (SuperGrok) or `XAI_API_KEY` exists, without making any network requests.
- **Injection point**: it is injected only in the "no saved configuration" branch of `_get_platform_tools()`. In other words, if the user has explicitly saved a toolset list via `hermes tools`, auto-enabling **will not trigger**.
- **Priority**: `agent.disabled_toolsets: [x_search]` can still override auto-enabling and force the toolset off.

## Related Pages

- [[tool-registry-architecture]] — Central tool registry (the Registry organizes tools by toolset)
- [[model-tools-dispatch]] — The tool orchestration layer filters tool definitions by toolset
- [[mcp-and-plugins]] — Plugins dynamically register and extend toolsets

## Related Files

- `toolsets.py` — Toolset definition and resolution
- `tools/registry.py` — Central tool registry
- `model_tools.py` — Tool orchestration, `_discover_tools()`, `handle_function_call()`
- `hermes_cli/tools_config.py` — Tool enable/disable configuration
