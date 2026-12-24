# Bead: bob-cli-161 — A repeated merge into an area section names what was typed, not the heading

[Bead Pages](../README.md) / bob-cli-161

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-152.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.land/README.md) · **Size:** small
**Created:** 2026-12-24 16:47:00 EST

## Description

Proposed by bob-cli-152.1.2 (note #4), reproduced and triaged by the bob-cli-152.1 land agent on bob-cli 6eaea565c (grammar 63), 2026-12-24. Older than that epic, which only made `>` accept more notes.

Root cause: `target_descriptor` in `src/native/task_merge/plan.rs` only knows the real heading when something is written. Records, notebooks, and prose notes already show the real heading on a repeat, so only area and project sections need the fix. It affects tasks and readings.

---

\## Bug

- **Location:** `src/native/task_merge/plan.rs target_descriptor`

In a note with `## Ideas`, run `bob task merge -o -i work -s ideas dev:second` twice. The first run says “Ideas”, the second says “ideas”.

Wrong name in the terminal, in JSON `target.section`, and on the Mac card.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-161: A repeated merge into an area section names what was typed, not the heading [open]"]
```
