# Bead: bob-cli-xc — Reconcile deletes indented paragraphs under a blocked or canceled task link

[Bead Pages](../README.md) / bob-cli-xc

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-x9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-x9.land.md) · **Size:** small
**Created:** 2026-12-12 20:15:07 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-xa][1] | Both decide what counts as an authored note under a task link |
| related | [bead:bob-cli-xd][2] | Same planner function (plan_structural_changes), so the fixes can collide |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-xa/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-xd/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-x9.2 (PROPOSED FOLLOW-UP note #3), reproduced and triaged by the bob-cli-x9 land agent.

**Root cause.** The canceled-link pass and blocked-link consumption (both in `src/native/task_status_hooks/structure.rs`) keep a link-only bullet only when a child *list item* survives. A continuation paragraph indented under the bullet is not a list item, so the bullet is removed and the paragraph goes with it.

This loss is older than epic bob-cli-x9, and the epic's plan kept the rule on purpose ("no child list item survives → removed"). `decisions:consumption-keeps-notes-and-recorded-time` says consuming a link keeps notes, so indented prose arguably counts.

**Fix.** Treat any nonblank indented line the pass would otherwise delete as an authored note, in both passes. Keep the removal when only blank lines remain. Update the rule table in `docs/task-status-hooks.md`.

---

\## Bug

- **Location:** `src/native/task_status_hooks/structure.rs plan_structural_changes (canceled links) and blocked-link consumption
`

At e697024a: task `- [-] #task Gone ^gone`; an open Pomodoro holds `  - [[tasks#^gone]]` followed by `    a paragraph I wrote under it`. Run `bob task reconcile`. Both lines are deleted. With `    - a note` instead of the paragraph, the note is kept.


Reconcile runs unattended, so the paragraph disappears without anyone seeing it. A recovery copy exists under the bob state directory.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xc: Reconcile deletes indented paragraphs under a blocked or canceled task link [ready]"]
```
