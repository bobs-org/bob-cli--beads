# Bead: bob-cli-18c — O on a task in a later topic of ## Tasks opens the new line far above it, at the intake

[Bead Pages](../README.md) / bob-cli-18c

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16k.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.land/README.md) · **Size:** small
**Created:** 2026-12-26 17:47:35 EST

## Description

Proposed by bob-cli-16k.1.8 (note #1) and reproduced by the bob-cli-16k.1 land agent at bob-plugins 6f56d96a. It happens with the old lane titles too, so the split sections did not cause it.

**Root cause.** `openLineEnclosingGroup` (`plugins/task-status-cycler/src/199b-open-line-plan.js`) walks up from the task and stops at the first status-group heading. It passes authored headings on the way, so a group that ended above the task's own topic still counts as its group.

**Fix.** Accept a group heading only when its section contains the task. A heading of the same or a higher level between the two ends the group. Cover `### Blocked`, `### Review`, `### In Progress` and `### Next` before an authored `###` topic, and groups nested inside a topic.

---

\## Bug

- **Location:** `plugins/task-status-cycler/src/199b-open-line-plan.js, openLineEnclosingGroup`

In a note with ## Tasks, an intake task, "### Blocked" with a [?] task, then "### Kitchen" with the tasks oven and sink, run planOpenLine(text, <sink line>, "above", today). It inserts before the "### Blocked" heading. Without the Blocked group it inserts right above sink, as it should.

O puts the new task in the wrong part of the note, away from the topic Bryan is typing in.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-18c: O on a task in a later topic of ## Tasks opens the new line far above it, at the intake [open]"]
```
