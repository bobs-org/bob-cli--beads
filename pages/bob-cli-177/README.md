# Bead: bob-cli-177 — bob task merge advises \`add &dev:disk\`, which only works in a capture

[Bead Pages](../README.md) / bob-cli-177

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16l.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.land/README.md) · **Size:** small
**Created:** 2026-12-25 19:25:52 EST

## Description

Proposed by bob-cli-16l.1.5 (note #2); reproduced and triaged by the bob-cli-16l.1 land agent on 2026-12-25, bob-cli 96d30e761 and bob-plugins a84da0da. The epic did not cause it. The wording is older; the epic's picker only shows it to more people.

Root cause: `build_consequences` and `hint_for_key` in `src/native/task_merge/plan.rs` always append the `&note:id` capture token. Only capture `>` should. Elsewhere say what is lost and leave the token out. Then rerun bob-plugins `scripts/record-send-task-fixtures.cjs`.

---

\## Bug

- **Location:** `src/native/task_merge/plan.rs (build_consequences, hint_for_key)`

With ^waiting depending on ^disk in dev.md, run `bob task merge -d -i dev_ideas dev:waiting`. The warning ends in `add &dev:disk`.

Misleading advice in the terminal and in the picker.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-177: bob task merge advises `add &dev:disk`, which only works in a capture [open]"]
```
