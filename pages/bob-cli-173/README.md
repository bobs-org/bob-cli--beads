# Bead: bob-cli-173 — Section menu after \`\>\` is empty for a quoted name with a plus, such as #"C++"

[Bead Pages](../README.md) / bob-cli-173

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16l.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.land/README.md) · **Size:** large
**Created:** 2026-12-25 19:19:32 EST

## Description

Proposed by bob-cli-16l.1.2 (note #2); reproduced and triaged by the bob-cli-16l.1 land agent on 2026-12-25, bob-cli 96d30e761 and bob-plugins a84da0da. The epic did not cause it.

`bob task merge -s '"C++"'` takes the name. The cause is not pinned down: the `+` inside the quotes is probably read as the `+id` of the destination. The Ctrl+Shift+M picker works around it by saying that Bob can't file under “C++” here; drop that text in bob-plugins `252-send-task-model.js` once this works, and rerun `scripts/record-send-task-fixtures.cjs`.

---

\## Bug

- **Location:** `src/native/capture_language/completion.rs (transfer completion fields)`

With an area note sase.md, run `bob capture-complete` at the end of `@dev+x > @sase#"C++"`: no candidates and no warning. `@dev+x > @sase#"iOS"` returns a create row.

No way to pick or create a section with a plus in its name after `>`.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-173: Section menu after `&gt;` is empty for a quoted name with a plus, such as #\"C++\" [open]"]
```
