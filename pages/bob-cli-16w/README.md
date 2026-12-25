# Bead: bob-cli-16w — Dependency promotion skips conflict-copy tasks

[Bead Pages](../README.md) / bob-cli-16w

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16i--1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-16i.md) · **Size:** small
**Created:** 2026-12-25 09:22:43 EST

## Description

\## Bug

- **Location:** `plugins/block-id-prompt/src/121-plugin-pomodoro-dependencies.js`

Pass a blocked live task and an open prerequisite in _conflicts/copy.md to planTaskLinkBlockConsumption; updatesByPath contains the conflict copy with its prerequisite changed from [ ] to [*].

Consuming a blocked task link can write task status into a saved conflict snapshot and change the historical record.

## References

- file:explicit:7ca8d18612b5d2b277b3ce95
- [plan:202612/conflict\_copy\_task\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/conflict_copy_task_links.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-16w: Dependency promotion skips conflict-copy tasks [open]"]
```
