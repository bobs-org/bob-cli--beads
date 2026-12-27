# Bead: bob-cli-18m — Open the Task Card on a Task Link to a closed task

[Bead Pages](../README.md) / bob-cli-18m

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-17y.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.land/README.md) · **Size:** medium
**Created:** 2026-12-26 19:21:45 EST

## Description

Proposed by bob-cli-17y.1.6 (note #2, PROPOSED FOLLOW-UP), triaged by the bob-cli-17y.1 land agent.

`openLinkPicker` in `plugins/bob-navigation-hotkeys/src/500-plugin-transclusion-and-link-picker.js` refuses a Task Link whose target is closed, for every Task Card stage. The resolver already has an `allowClosed` option that the link picker does not use. On the task itself, `a` on a closed task that has an agent opens the run face, so the same task gives two answers depending on where you press the key.

Opening the card on such a link means each row needs its closed-task answer: Agent shows the run face, and rows that need an open task are dimmed with their reason. `leaveTaskCardAgentStage` in `355-picker-task-card-agent-stage.js` has a special case for closed linked tasks that would then change.

---

\## Feature proposal

Open the Task Card on a Task Link whose target is closed, so 'a' shows that task's agents from the link. Rows that need an open task are dimmed with their reason.

The refusal is older than bob-cli-17y.1 and applies to every Task Card stage, so changing it goes beyond the Agent stage.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-18m: Open the Task Card on a Task Link to a closed task [open]"]
```
