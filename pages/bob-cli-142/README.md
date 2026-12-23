# Bead: bob-cli-142 — Task Card Tags footer keeps saying "nothing to apply" after a tag is staged

[Bead Pages](../README.md) / bob-cli-142

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-13p.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.land/README.md) · **Size:** small
**Created:** 2026-12-23 04:18:35 EST

## Description

Proposed by `bob-cli-13p.6` (note #3), seen in real Obsidian and confirmed in the code by the
`bob-cli-13p` land agent. The same code is on the base (`89887cad`).

After a tag is staged in the Task Card's Tags stage, the footer hints still say "nothing to
apply" instead of "apply 1 change".

Root cause: `refreshTaskCardTagsStageModel` in
`plugins/bob-navigation-hotkeys/src/354-picker-task-card-tags-stage.js` passes the new
`footerHints` only when `resultsEl` is missing. On an open card `resultsEl` exists, so it calls
`renderAll({})` and keeps the hints from when the stage opened. The tests miss it because they
run without `resultsEl`.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-navigation-hotkeys/src/354-picker-task-card-tags-stage.js (refreshTaskCardTagsStageModel)`

Open the Task Card on a task, open Tags and stage one tag. The footer hints still read "nothing to apply".

The card says a pending change does not exist.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-142: Task Card Tags footer keeps saying \"nothing to apply\" after a tag is staged [open]"]
```
