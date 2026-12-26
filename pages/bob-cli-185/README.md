# Bead: bob-cli-185 — Task mark refreshes update every hidden editor on each review walk landing

[Bead Pages](../README.md) / bob-cli-185

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-17p.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.land/README.md) · **Size:** medium
**Created:** 2026-12-26 15:29:19 EST

## Description

Proposed by bob-cli-17p.1.5 (note #3), confirmed in the code by the bob-cli-17p.1 land
agent at bob-plugins b7a3d8d1. The epic did not cause it: this refresh has always gone to
every open editor.

Root cause: `refreshTaskTagMarkEditors` loops over every Markdown leaf and dispatches a
refresh effect to each editor, shown or not. It is called directly, so it does not go
through the burst lanes that `api.landingHold` pauses.

On athena, with five open tabs, about 96 hidden editor updates per landing remain
(median), and this function alone costs about 52 ms per landing.

Fix: do what property cards do since bob-plugins 6eae5713 (`240d`). Skip an editor that is
not displayed, remember it, and update it once when it is shown. Run the refresh in a
burst lane so that a landing can hold it. The remembered-editor bookkeeping in `240d` can
probably be shared instead of copied. Extend the hidden-tab assertion in
`scripts/test-walk-landing-performance.cjs` to task marks.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-ledger-tools/src/264-plugin-task-tag-marks.js (refreshTaskTagMarkEditors)`

Run the profiler's --landings 10 mode on athena with five tabs and read 'Updates to hidden editors': median 96, worst 116 on 2026-12-26.

About 52 ms of every landing goes to tabs nobody can see.

## References

- file:explicit:b64de53c9d76c661279916fa

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-185: Task mark refreshes update every hidden editor on each review walk landing [open]"]
```
