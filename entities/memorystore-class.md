---
title: MemoryStore Class
created: 2026-04-07
updated: 2026-04-07
type: entity
tags: [component, memory, module]
sources: [hermes-agent source-code analysis 2026-04-07]
---

# MemoryStore Class

## Location

`tools/memory_tool.py`

## Overview

MemoryStore is the core class of the memory system, managing read/write operations on MEMORY.md and USER.md.

## Constructor

```python
class MemoryStore:
    def __init__(self, memory_char_limit=2200, user_char_limit=1375):
        self.memory_entries: List[str] = []
        self.user_entries: List[str] = []
        self.memory_char_limit = memory_char_limit
        self.user_char_limit = user_char_limit
        self._system_prompt_snapshot: Dict[str, str] = {"memory": "", "user": ""}
```

## Core Methods

### `load_from_disk()`

Loads entries from disk and captures a frozen snapshot.

### `add(target, content) -> Dict`

Adds a new entry, checking for duplicates and character limits.

### `replace(target, old_text, new_content) -> Dict`

Replaces an entry using short unique-substring matching.

### `remove(target, old_text) -> Dict`

Removes the entry containing the specified text.

### `format_for_system_prompt(target) -> Optional[str]`

Returns the frozen snapshot for system prompt injection.

## Key Design

- **Frozen snapshot pattern** — the system prompt remains unchanged for the duration of the session
- **Atomic writes** — temp file + os.replace() guarantees consistency
- **File locking** — fcntl.flock() for concurrency safety
- **Security scanning** — detects injection and leakage patterns

## Related Pages

- [[memory-system-architecture]] — overall architecture of the memory system
- [[skills-and-memory-interaction]] — interaction design between skills and memory
- [[security-defense-system]] — security scanning of memory content

## Related Files

- `tools/memory_tool.py` — implementation
- `agent/memory_manager.py` — manager
- `agent/prompt_builder.py` — system prompt integration
