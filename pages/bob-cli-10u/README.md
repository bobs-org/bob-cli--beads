# Bead: bob-cli-10u — taskRecurBlockEnd swallows following headings and prose during recurring task close and reopen

[Bead Pages](../README.md) / bob-cli-10u

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.jv](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.jv/README.md) · **Size:** small
**Created:** 2026-12-18 15:04:00 EST

## Description

\## Bug

- **Location:** `bob-plugins/plugins/bob-ledger-tools/src/145c-task-recur-planner.js (taskRecurBlockEnd, taskRecurChildren)`

Run helpers.taskRecurPlanClose({ contents, taskLine: 0, clock: '2026-12-18T14:53', kind: 'done' }) via bob-plugins/scripts/ledger-tools-harness.cjs on a recurring task with a named drawer followed by a blank line and '### Next & In Progress' before the next task. taskRecurBlockEnd only breaks on list items (item && item.indent <= indent), not on non-list lines with indent <= parent indent (unlike Rust bob-cli src/native/task_recur/spawn.rs which uses child_block_end_line), so the blank line and '### Next & In Progress' are included in the drawer's child range and moved into the spawned occurrence above LINKS and the closed occurrence. taskRecurChildren (lines 90-95) and taskRecurPlanReopenReversal (lines 454, 463) share the same boundary check.

Closing or reopening a recurring task in Obsidian directly above a Markdown heading or column-0 prose paragraph silently moves that heading/prose into the recurring task block (inside its last child/drawer), corrupting note section structure and diverging from bob-cli.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10u: taskRecurBlockEnd swallows following headings and prose during recurring task close and reopen [open]"]
```
