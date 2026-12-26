# Bead: bob-cli-174 — \`\>\` never offers to create a notebook section whose name starts an existing one

[Bead Pages](../README.md) / bob-cli-174

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16l.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.land/README.md) · **Size:** large
**Created:** 2026-12-25 19:22:30 EST

## Description

Proposed by bob-cli-16l.1.2 (note #3); reproduced and triaged by the bob-cli-16l.1 land agent on 2026-12-25, bob-cli 96d30e761 and bob-plugins a84da0da. The epic did not cause it.

Areas, prose notes and records return the exact row for the quoted form; only notebooks do not. The warning is built in `src/native/capture_language/notebook.rs` (about line 315). When it works, rerun bob-plugins `scripts/record-send-task-fixtures.cjs`.

---

\## Bug

- **Location:** `src/native/capture_complete (notebook sections after `>`), src/native/capture_language/notebook.rs:315`

In a notebook dev_ideas.md with `## Git`, run `bob capture-complete` at the end of `@dev+x > @dev_ideas#gi`: only Git, with the warning Write `#"Gi"` to create it. At the end of `@dev+x > @dev_ideas#"Gi"`: still only Git. `@dev+x > @dev#"Futur"` in an area returns Future Work and a create row for Futur.

Such a section can only be made by typing the whole capture blind.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-174: `&gt;` never offers to create a notebook section whose name starts an existing one [open]"]
```
