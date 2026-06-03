---
title: Context References (@ Reference System)
created: 2026-04-10
updated: 2026-04-10
type: concept
tags: [context, references, input, architecture]
sources: [agent/context_references.py, cli.py]
---

# Context References (@ Reference System)

## Overview

Hermes supports referencing external content in user input using the `@` prefix. The system automatically expands these into actual content before sending to the LLM and injects them into the message.

## Supported Reference Types

| Syntax | Effect | Example |
|------|------|------|
| `@file:path` | Inject file content | `@file:src/main.py` |
| `@file:path:line` | Inject specific lines of a file | `@file:main.py:10-50` |
| `@folder:path` | Inject directory structure | `@folder:src/` |
| `@diff` | Inject the current git diff | `take a look at what's wrong with @diff` |
| `@staged` | Inject git staged changes | `review the code in @staged` |
| `@url:address` | Fetch and inject web page content | `@url:https://example.com` |
| `@git:ref` | Inject git object content | `@git:HEAD~1` |

## Processing Flow

```text
User input: "help me look at what's wrong with @file:main.py and @diff"
    ↓
parse_context_references() — regex match all @ references
    ↓
_expand_reference() — expand each one into actual content
    ↓
Security checks:
  - path must be within cwd or allowed_root (prevent path escape)
  - reject sensitive files (.ssh/*, .env, .netrc, etc.)
  - total injection must not exceed 50% of the context window (hard limit); warn above 25%
    ↓
Injected into an "--- Attached Context ---" block at the end of the message
    ↓
Sent to the LLM (the @ reference markers are removed from the original text)
```

## Security Mechanisms

**Sensitive file interception**: the following paths are refused for injection:
- `~/.ssh/*` (keys, config)
- `~/.bashrc`, `~/.zshrc`, `~/.profile` (shell configuration)
- `~/.netrc`, `~/.pgpass`, `~/.npmrc`, `~/.pypirc` (credential files)
- `skills/.hub/` (internal files of the skill repository)

**Injection size limits**:
- Hard limit: injected content must not exceed **50%** of the model's context window
- Soft limit: a warning is printed when it exceeds **25%**
- When the hard limit is exceeded, the entire reference operation is rejected (`blocked=True`)

**Path safety**: after a reference path is resolved to an absolute path, it must fall within `cwd` or `allowed_root`, preventing path traversal attacks of the `@file:../../etc/passwd` type.

## Difference from Context Files

| | Context References (@ references) | Context Files (AGENTS.md, etc.) |
|---|---|---|
| Trigger | user actively writes `@` in input | automatically loaded by the system |
| Injection location | end of the user message | system prompt |
| Content source | file/diff/URL/git | fixed file names |
| Lifecycle | single turn | entire session |

## Related Pages

- [[prompt-builder-architecture]] — loading mechanism for Context Files (AGENTS.md, etc.)
- [[security-defense-system]] — the security check framework

## Key Source Files

| File | Responsibility |
|------|------|
| `agent/context_references.py` | reference parsing, expansion, security checks |
| `cli.py` | entry point that calls `preprocess_context_references()` |
