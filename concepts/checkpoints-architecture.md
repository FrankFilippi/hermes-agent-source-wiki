---
title: Checkpoint Manager v2 — Transparent Filesystem Snapshots
created: 2026-05-14
updated: 2026-05-14
type: concept
tags: [checkpoint, git, shadow-store, snapshot, prune, architecture, module]
sources: [tools/checkpoint_manager.py]
version: v0.13.0
---

# Checkpoint Manager v2 — Transparent Filesystem Snapshots

## Overview

`tools/checkpoint_manager.py` (1638 lines) automatically creates a shadow-git snapshot **every turn** before `write_file` / `patch` / `terminal --dangerous`, letting users roll back to the state before any turn. v0.13.0 is a major rewrite (**v2**) that changes the *per-project* shadow repo into a *single shared bare-ish store*, with object deduplication + real pruning.

> Key positioning: **this is not a tool** — the LLM never sees the checkpoint manager in any schema. It is transparent infrastructure, controlled by the `checkpoints` config flag or the `--checkpoints` CLI flag.

## v1 → v2 Changes

### Problems with v1 (comment at `tools/checkpoint_manager.py:24-30`)

- One full shadow git repo per working directory
- Objects not deduplicated across projects
- Disk usage exploded for multi-project users
- Pruning was effectively useless

### v2 design: single shared store

```
~/.hermes/checkpoints/
    store/                           ← single bare-ish git repo
        HEAD, config, objects/       ← git internals (shared across projects)
        refs/hermes/<hash16>         ← per-project branch tip
        indexes/<hash16>             ← per-project git index
        projects/<hash16>.json       ← {workdir, created_at, last_touch}
        info/exclude                 ← shared default exclude rules
    .last_prune                      ← auto-prune idempotency marker
    legacy-<timestamp>/              ← auto-migrated pre-v2 per-project shadow repos
```

`hash16` is the first 16 characters of the SHA hash of the working directory, used as a namespace.

## Automatic Migration

`migrate_legacy_shadows()` (`tools/checkpoint_manager.py:340`):

- On the first v2 init, scans `CHECKPOINT_BASE`
- Moves *any pre-v2 shadow repo* (a top-level directory containing a `HEAD` file) + stray directories into the `legacy-<timestamp>/` subdirectory
- v2-reserved top-level entries (`store/`, `.last_prune`, `legacy-*`) are skipped
- v2 starts from a clean state; old data can be recovered manually or cleaned up by retention along with the legacy folders

## Implementation Highlights

### Complete git-state isolation

The three environment variables `GIT_DIR` + `GIT_WORK_TREE` + `GIT_INDEX_FILE` all point to the shared store — they do **not** pollute the user's project directory `.git/`:

```python
env = {
    "GIT_DIR":        store_dir,
    "GIT_WORK_TREE":  workdir,
    "GIT_INDEX_FILE": store_dir / "indexes" / hash16,
}
```

Each commit uses the namespaced branch `refs/hermes/<hash16>`, with objects deduplicated.

### `DEFAULT_EXCLUDES` (line 78-117)

Predefined global ignores, covering:

- Dependencies / build outputs: `node_modules/`, `dist/`, `build/`, `target/`, `.next/`, `.nuxt/`
- Caches: `__pycache__`, `*.pyc`, `.pytest_cache`, `.mypy_cache`, `.ruff_cache`, `coverage/`
- Virtual environments: `.venv/`, `venv/`, `env/`
- VCS: `.git/`, `.hg/`, `.svn/`
- Hermes conventions: `.worktrees/` (avoid recursively snapshotting sibling worktrees)
- Compiled/binary: `*.so`, `*.dylib`, `*.dll`, `*.o`, `*.a`, `*.jar`, `*.class`

### Prune (`prune_checkpoints` line 1223)

```python
def prune_checkpoints(
    retention_days: int = 7,
    *,
    max_total_size_mb: int = 0,
) -> dict:
```

Three steps:

1. **Orphan**: refs whose `workdir` field no longer exists (the project was deleted) → delete
2. **Stale**: `last_touch` older than `now - retention_days * 86400` → delete
3. **Size cap**: when `max_total_size_mb > 0`, delete oldest checkpoints per project until total size drops below the threshold

Finally `git gc --prune=now` reclaims unreferenced objects. `legacy-*` directories are also auto-cleaned by retention.

The `.last_prune` file provides idempotency protection, preventing prune from running repeatedly across multiple hermes startups.

## Trigger Conditions

`maybe_checkpoint_before_tool()` (constructor line 601) — *at most once per turn*:

- When a tool name is `write_file` / `patch` / `terminal` with a destructive flag → take a snapshot **before** the tool executes
- Multiple writes within the same turn snapshot only on the first one — preserving all uncommitted changes intact up to the next turn

## User Interface

```
hermes checkpoints list                    # snapshots for the current project
hermes checkpoints show <id>               # view the diff
hermes checkpoints rollback <id>           # roll back to a snapshot
hermes checkpoints prune                   # run prune immediately
hermes checkpoints config                  # view retention/cap config
```

`hermes_cli/checkpoints.py` exposes the CLI; the slash command `/checkpoints` shares the same argparse surface.

## Configuration (`config.yaml`)

```yaml
checkpoints:
  enabled: true
  retention_days: 7         # expire after 7 days
  max_total_size_mb: 500    # total disk-space cap; 0 = unlimited
```

## Verification Summary

| Claim | Verification |
|------|------|
| Single shared store | `tools/checkpoint_manager.py:71` `_STORE_DIRNAME = "store"` |
| Objects deduplicated across projects | Single `objects/` directory + namespace refs `refs/hermes/<hash16>` |
| Per-project namespace | Via `hash16` SHA prefix |
| Auto-migration of pre-v2 | `migrate_legacy_shadows()` line 340 |
| Real prune | `prune_checkpoints` line 1223, including `git gc --prune=now` |
| Size cap | `max_total_size_mb` line 589 + `_enforce_size_cap()` line 1087 |
| Does not pollute user's `.git/` | `GIT_DIR` + `GIT_WORK_TREE` + `GIT_INDEX_FILE` all point to the shared store |
| Invisible to the LLM | `tools/checkpoint_manager.py:12` — "This is NOT a tool" |

## Related Pages

- [[worktree-isolation]] — `.worktrees/` sibling directories are actively excluded by checkpoints
- [[security-defense-system]] — `terminal`'s dangerous command patterns + checkpoints as a rollback safety net
- [[cli-architecture]] — the `/checkpoints` slash command

## Related Files

- `tools/checkpoint_manager.py` — main implementation (1638 lines)
- `hermes_cli/checkpoints.py` — `hermes checkpoints` CLI
