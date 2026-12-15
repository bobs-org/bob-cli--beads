# Bead: bob-cli-xd — Reconcile deletes a prose line when its completed task link is a duplicate

[Bead Pages](../README.md) / bob-cli-xd

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-x9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-x9.land.md) · **Size:** small
**Created:** 2026-12-12 20:15:13 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-xc][1] | Same planner function (plan_structural_changes), so the fixes can collide |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-xc/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-x9.2 (PROPOSED FOLLOW-UP note #4), reproduced and triaged by the bob-cli-x9 land agent.

**Root cause.** In `plan_structural_changes` (`src/native/task_status_hooks/structure.rs`), a childless bullet whose links are all completed and already present in the destination entry is deleted whole. The check looks only at the bullet's links, not at other text on the line. Lines that lose a canceled link in the same pass are already guarded (`bullet.dedicated || !canceled_lines.contains(..)`), so the same `dedicated` test is available.

**Fix.** Delete the duplicate only when the bullet is a dedicated link. For a line with other text, keep the line (and decide whether its link is struck in place or moves with it). Check `plan_duplicate_line_removals` for the same gap. Predates epic bob-cli-x9.

---

\## Bug

- **Location:** `src/native/task_status_hooks/structure.rs plan_structural_changes (completed-link dedupe)
`

At e697024a: `- [x] #task Finished ^done`; today's note has an open `Current` entry holding `  - ~~[[tasks#^done]]~~` and a later open `Later` entry holding `  - wrote it up in [[tasks#^done]]`. Run `bob task reconcile`. It reports "removed duplicate task-link lines: line 6 - wrote it up in [[tasks#^done]]", deletes that line, then removes the emptied `Later` Pomodoro.


The unattended reconcile deletes prose the user wrote, and can delete the planned Pomodoro that held it.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xd: Reconcile deletes a prose line when its completed task link is a duplicate [ready]"]
```
