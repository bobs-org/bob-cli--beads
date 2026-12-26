# Bead: bob-cli-175 — bob capture reports merges\[\].target.line from before the note is settled

[Bead Pages](../README.md) / bob-cli-175

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16l.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.land/README.md) · **Size:** small
**Created:** 2026-12-25 19:22:43 EST

## Description

Proposed by bob-cli-16l.1.3 (note #1); reproduced and triaged by the bob-cli-16l.1 land agent on 2026-12-25, bob-cli 96d30e761 and bob-plugins a84da0da. The epic did not cause it.

Root cause: `src/native/capture/transfer.rs` passes on the line that the planner found, and capture then settles the note's Tasks section, which moves everything below it. `bob task merge` fixed this in daa7b9073 with `settle_lines` in `src/native/task_merge/command.rs`; capture can reuse the same line map.

---

\## Bug

- **Location:** `src/native/capture/transfer.rs`

In an area note tt.md with four ungrouped tasks in different lanes and `## Ideas` on line 15, run `bob capture -f json '@tt+a > @tt#Ideas'`. It reports `target.line` 15; the heading is on line 24 afterwards.

Wrong line in capture JSON for any merge into a note whose Tasks section is regrouped by the same write.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-175: bob capture reports merges[].target.line from before the note is settled [open]"]
```
