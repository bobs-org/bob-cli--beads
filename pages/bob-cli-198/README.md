# Bead: bob-cli-198 — Reopening a recurring task leaves its new copy when a reset requirement stands above a moved one

[Bead Pages](../README.md) / bob-cli-198

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-18w.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.land/README.md) · **Size:** small
**Created:** 2026-12-28 00:39:09 EST

## Description

Proposed by `bob-cli-18w.1.1` (note #2), triaged by the `bob-cli-18w.1` land agent.

Reopening a recurring task should take back its untouched new copy. It does not when a
requirement that was reset stands above one that moved as it was. The reversal answers
`SpawnEdited`, although nobody edited the copy.

Cause, read in the code: `reconstruct_preclose` puts the rows that moved before the rows
that stayed, whatever their original order. The rebuilt task then differs from the one
that was closed. The defect is older than the epic. The lifecycle vector added in
`6dd8bd9e7` uses the order that works.

Fix: rebuild the original order, or compare requirement branches without their order.
Add a lifecycle vector for the failing order and check the twin in bob-plugins
(`145c-task-recur-planner.js`).

---

\## Bug

- **Location:** `src/native/task_recur/spawn.rs (reconstruct_preclose)`

Close a recurring task whose rows are '- [-] Dropped step' above '- [ ] Open step', then reopen it: plan_reopen_reversal gives SpawnEdited. With the rows in the other order it gives Pristine. The phase ran this as a unit probe.

Reopening leaves both the reopened task and its next occurrence open.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-198: Reopening a recurring task leaves its new copy when a reset requirement stands above a moved one [open]"]
```
