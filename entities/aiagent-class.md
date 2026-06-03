---
title: AIAgent Class
created: 2026-04-07
updated: 2026-05-19
type: entity
tags: [component, agent, module]
sources: [hermes-agent source-code analysis 2026-05-19 (v0.14.0)]
---

# AIAgent Class

## Location

`run_agent.py:326` (class definition)

## Overview

AIAgent is the core conversation-loop class of Hermes Agent, responsible for managing LLM interactions, tool calls, and session state. Starting with v0.14.0, `run_agent.py` underwent a large-scale refactor: the class **still resides in `run_agent.py`**, but core implementations such as `__init__`, `run_conversation`, `_build_system_prompt`, tool execution, and the Codex runtime have all been extracted into submodules under `agent/`, leaving only **thin forwarder methods** in the class body.

`run_agent.py` was refactored: about 12 helper modules were extracted into the `agent/` package, and many methods on AIAgent are now just thin forwarders, with the real implementation living in modules under `agent/`.

## Constructor

`__init__` (`run_agent.py:349`) is itself a forwarder, passing all arguments through unchanged to `init_agent()` in `agent/agent_init.py`.

```python
class AIAgent:
    def __init__(self,
        base_url: str = None,
        api_key: str = None,
        provider: str = None,
        api_mode: str = None,           # e.g. "codex_app_server"
        model: str = "",                # defaults to empty string, resolved at runtime to "anthropic/claude-opus-4.6"
        max_iterations: int = 90,
        tool_delay: float = 1.0,
        enabled_toolsets: list = None,
        disabled_toolsets: list = None,
        quiet_mode: bool = False,
        save_trajectories: bool = False,
        platform: str = None,           # "cli", "telegram", etc.
        session_id: str = None,
        skip_context_files: bool = False,
        load_soul_identity: bool = False,
        skip_memory: bool = False,
        iteration_budget: "IterationBudget" = None,
        fallback_model: dict = None,
        credential_pool=None,
        checkpoints_enabled: bool = False,
        pass_session_id: bool = False,
        # ... 60+ parameters total: routing params, a dozen-plus callbacks, etc.
    ):
        """Forwarder — see agent.agent_init.init_agent"""
        from agent.agent_init import init_agent
        init_agent(self, ...)
```

## Core Methods

Most methods in the class are forwarders that delegate the implementation to submodules under `agent/`:

| Method | Location | Forwarding Target |
|------|------|----------|
| `chat(message, stream_callback=None) -> str` | `run_agent.py:3880` | internally calls `run_conversation`, returns `final_response` |
| `run_conversation(...)` | `run_agent.py:3867` | `agent/conversation_loop.py:187` `run_conversation()` |
| `_build_system_prompt(...)` | `run_agent.py:2164` | `agent/system_prompt.py` `build_system_prompt()` |
| `_build_system_prompt_parts(...)` | `run_agent.py:2159` | `agent/system_prompt.py` `build_system_prompt_parts()` |
| `_run_codex_app_server_turn(...)` | `run_agent.py:3894` | `agent/codex_runtime.py` `run_codex_app_server_turn()` |
| `_execute_tool_calls(...)` | `run_agent.py` | `agent/tool_executor.py` `execute_tool_calls_sequential/concurrent` |
| `_sanitize_api_messages(...)` | `run_agent.py:2196` | `agent/agent_runtime_helpers.py` `sanitize_api_messages()` |

### `chat(self, message: str, stream_callback: Optional[callable] = None) -> str`

Simple interface, returns the final response string.

### `run_conversation(self, user_message: str, system_message: str = None, conversation_history: List[Dict] = None, task_id: str = None, stream_callback: Optional[callable] = None, persist_user_message: Optional[str] = None) -> Dict[str, Any]`

Full interface, returns a `{final_response, messages}` dictionary. The actual loop logic lives in `agent/conversation_loop.py`.

`AIAgent.run_conversation` is itself just a forwarder at `run_agent.py:3859`; the real implementation is `run_conversation` at `agent/conversation_loop.py:187` (which takes a leading `agent` parameter). `_build_system_prompt` (`run_agent.py:2156`) is likewise a forwarder → `build_system_prompt` in `agent/system_prompt.py`.

## Conversation Loop

The implementation lives at `agent/conversation_loop.py:187`:

```python
agent.iteration_budget = IterationBudget(agent.max_iterations)
api_call_count = 0

# Optional codex_app_server runtime: the entire turn is handed off to the codex app-server subprocess
if agent.api_mode == "codex_app_server":
    return agent._run_codex_app_server_turn(...)

while (api_call_count < agent.max_iterations
       and agent.iteration_budget.remaining > 0) or agent._budget_grace_call:
    api_call_count += 1
    # ... make API call
    if assistant_message.tool_calls:
        agent._execute_tool_calls(assistant_message, messages,
                                  effective_task_id, api_call_count)  # → agent/tool_executor.py
    else:
        return final_response
```

## Key Characteristics

- **Fully synchronous** — does not use asyncio
- **Forwarder architecture** — slim class body, with the implementation spread across `agent/` submodules
- **Tool loop** — supports multi-round tool calls, with both sequential and concurrent execution paths
- **Iteration budget** — `IterationBudget` controls the maximum number of API calls
- **Platform awareness** — injects different prompts depending on the platform
- **Memory integration** — automatically loads and injects memory
- **Skills integration** — builds the skill index (with two-layer caching)
- **Context compression** — automatically manages context length
- **Codex runtime** — supports the `codex_app_server` / `codex_responses` api_mode
- **System prompt persistence** — the system prompt is stored in SessionDB; the Gateway reads it back when constructing a new AIAgent each turn, to reuse the prefix cache

## Related Pages

- [[agent-loop-and-prompt-assembly]] — the agent's core loop and system prompt assembly
- [[multi-agent-architecture]] — subagent delegation and the iteration budget system
- [[prompt-builder-architecture]] — system prompt construction architecture

## Related Files

- `run_agent.py` — `AIAgent` class definition and forwarder methods (4123 lines)
- `agent/agent_init.py` — `init_agent()`, constructor implementation (1504 lines)
- `agent/conversation_loop.py` — `run_conversation()`, conversation loop (4099 lines)
- `agent/system_prompt.py` — three-layer system prompt assembly (346 lines)
- `agent/tool_executor.py` — tool-call execution (910 lines)
- `agent/codex_runtime.py` — Codex app-server / Responses runtime (448 lines)
- `agent/agent_runtime_helpers.py` — message sanitization and other runtime helpers (2158 lines)
- `agent/prompt_builder.py` — system prompt text constants and context-file loading (1465 lines)
- `model_tools.py` — tool orchestration
