---
title: Git Worktree Isolation
created: 2026-04-10
updated: 2026-04-10
type: concept
tags: [git, worktree, isolation, parallel]
sources: [cli.py, hermes_cli/main.py, cli-config.yaml.example]
---

# Git Worktree Isolation

## Overview

Hermes supports using git worktrees to let **multiple agents operate on the same repository in parallel without conflicts**. Each agent session works in an isolated worktree branch, and file modifications do not affect one another.

## Usage

```bash
hermes -w              # create an isolated worktree at startup
hermes --worktree      # same as above
```

Or enable it globally in config.yaml:
```yaml
worktree: true         # automatically create a worktree every time you start inside a git repository
```

## How It Works

```text
hermes -w
    ↓
_setup_worktree()
    ↓
1. Detect whether the current directory is inside a git repository (error out if not)
2. Create a new worktree under .worktrees/ (git worktree add)
3. Create the branch hermes/hermes-{8-char random ID}, based on HEAD
4. Automatically add .worktrees/ to .gitignore
5. Copy the files listed in .worktreeinclude (gitignored but needed by the agent)
6. Switch CWD to the worktree directory
    ↓
The agent works in the isolated environment
    ↓
Session ends → _cleanup_worktree()
    ↓
Remove the worktree directory + branch (git worktree remove + git branch -D)
```

## The .worktreeinclude File

Some files are ignored by .gitignore but are needed by the agent (such as `.env`, `node_modules`). Create a `.worktreeinclude` in the project root:

```text
# One path per line; files and directories are supported
.env
node_modules
```

- Files: copied with `shutil.copy2`
- Directories: a symlink is created (to save disk space)
- Path-traversal attack protection: both the source path and the target path must be within their respective root directories

## Applicable Scenarios

- Multiple agents simultaneously modifying different parts of the same repository
- Protecting the main branch from being polluted by experimental changes
- Used together with multiple Profiles (different Profile + different worktree = fully isolated parallel development)

## Related Pages

- [[configuration-and-profiles]] — multi-Profile architecture
- [[multi-agent-architecture]] — multi-Agent collaboration

## Key Source

- `cli.py` — `_setup_worktree()` / `_cleanup_worktree()`
- `hermes_cli/main.py` — `-w`/`--worktree` argument parsing
