# Bead: bob-cli-17b — capture-complete refuses a quoted new drawer name that is close to an existing one

[Bead Pages](../README.md) / bob-cli-17b

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16l.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.land/README.md) · **Size:** large
**Created:** 2026-12-25 19:26:40 EST

## Description

Proposed by bob-cli-16l.1.7 (note #2); reproduced and triaged by the bob-cli-16l.1 land agent on 2026-12-25, bob-cli 96d30e761 and bob-plugins a84da0da. The epic did not cause it.

`bob task merge -D Sho` takes the name, so only the completion row is wrong: it keeps the near-miss refusal although the quotes ask for that exact title. The Ctrl+Shift+M picker works around it in `buildSendTaskDrawerRows` (bob-plugins `252c-send-task-tasks.js`). The reply is recorded in `scripts/fixtures/send-task/bob.json` (drawers, garden:beds, "Sho").

---

\## Bug

- **Location:** `src/native/capture_complete/drawers.rs`

With a drawer SHOPS under ^beds in garden.md, run `bob capture-complete` at the end of `@dev+x > @garden+beds#"Sho"`. The row for Sho has `refused`: did you mean `#shops`? write `#"Sho"` to create Sho.

The drawer cannot be picked in Mac Capture, only typed blind.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-17b: capture-complete refuses a quoted new drawer name that is close to an existing one [open]"]
```
