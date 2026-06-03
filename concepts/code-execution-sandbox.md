---
title: Code Execution Sandbox (execute_code)
created: 2026-04-10
updated: 2026-05-17
type: concept
tags: [sandbox, code-execution, tools, architecture]
sources: [tools/code_execution_tool.py]
---

# Code Execution Sandbox

## Overview

The `execute_code` tool lets the LLM write a Python script and run it in an isolated subprocess. The script can call back into a limited set of Hermes tools via RPC, compressing a multi-step tool chain into a single inference and reducing token consumption and latency.

## Core Value

```text
Traditional approach: 10 rounds of tool calls = 10 LLM inferences + 10 rounds of context bloat
execute_code: 1 LLM script-writing pass + 1 execution; intermediate results never enter context
```

## Sandbox Restrictions

### Allowed tools (only 7)

```python
SANDBOX_ALLOWED_TOOLS = [
    "web_search",      # search
    "web_extract",     # web page extraction
    "read_file",       # read file
    "write_file",      # write file
    "search_files",    # search files
    "patch",           # modify file
    "terminal",        # terminal command
]
```

### Resource limits

```python
DEFAULT_TIMEOUT = 300         # 5-minute timeout
DEFAULT_MAX_TOOL_CALLS = 50   # at most 50 tool calls
MAX_STDOUT_BYTES = 50_000     # output cap 50KB
MAX_STDERR_BYTES = 10_000     # error output cap 10KB
```

Can be overridden via `code_execution.*` in config.yaml.

## Two Communication Modes

| Mode | Applicable backend | Communication |
|------|---------|---------|
| **UDS (Unix Domain Socket)** | local | Parent process opens an RPC listener; child process calls tools over the socket |
| **File-based RPC** | Docker / SSH / Modal / Daytona | Child process writes request files → parent process polls → writes response files |

### Flow

```text
1. Parent process generates the hermes_tools.py stub (containing RPC functions)
2. Parent process starts the RPC listener (UDS socket or file-polling thread)
3. Child process executes the LLM-written script
4. The script calls hermes_tools.web_search(...) etc.
   → sent back to the parent via RPC → parent invokes the real tool → returns the result
5. Only the final stdout is returned to the LLM; intermediate results never enter context
```

## Relationship to the Terminal Backend

The execute_code script **runs inside the current terminal backend**. If the backend is Docker, the script runs inside Docker and calls back into the host's tools via file-based RPC.

## Post-Write Verification Chain — Delta Lint → LSP Diagnostics → File-Mutation Footer

Across v0.13.0 → v0.14.0, Hermes hardened "the agent knows immediately whether a file write went wrong" in three steps:

### 1. Delta Lint (v0.13.0+)

`tools/file_tools.py:1045,1061,1171`: after `write_file` + `patch` complete, automatically run Python / JSON / YAML / TOML syntax checks and **report only newly introduced errors** to the agent (pre-existing errors do not bother it).

### 2. LSP Semantic Diagnostics (v0.14.0+)

`agent/lsp/` (11 modules, ~4400 lines: `cli.py / protocol.py / client.py:930 / manager.py:644 / eventlog.py / install.py / servers.py:1040 / range_shift.py / workspace.py / reporter.py`):

After a write, run a **real language server** for **semantic analysis** — type errors, undefined symbols, missing imports, unreachable code — and surface them to the agent immediately. The LSP server is installed on demand by `agent/lsp/install.py`, and `agent/lsp/servers.py` maintains the catalog of servers for Python/TypeScript/Go/Rust, etc.

A major step up from plain syntax checking.

### 3. File-Mutation Verifier Footer (v0.14.0+)

`tools/file_state.py` + `agent/file_safety.py`: each turn, if a file was written/modified, **give the agent a footer** summarizing exactly what changed on disk (path, line count, delta). The agent immediately notices "I thought I wrote it but it didn't actually save" failures and no longer confidently reports success.

## Related Pages

- [[terminal-backends]] — which backend the script runs in
- [[large-tool-result-handling]] — overflow protection for tool results

## Key Source

- `tools/code_execution_tool.py` (1347 lines) — full sandbox implementation
- `tools/file_tools.py:1045,1061,1171` — Delta lint (v0.13.0+)
- `agent/lsp/` — LSP semantic diagnostics (v0.14.0+, 11 modules)
- `tools/file_state.py` + `agent/file_safety.py` — File-mutation footer (v0.14.0+)
