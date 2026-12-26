# Bead: bob-cli-18g — bob tick says "no changes" for a tasks pass that only regroups notes

[Bead Pages](../README.md) / bob-cli-18g

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16k.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.land/README.md) · **Size:** small
**Created:** 2026-12-26 17:48:23 EST

## Description

Proposed by bob-cli-16k.1.9 (note #5) and confirmed by the bob-cli-16k.1 land agent in the source at a86803d0d.

**Root cause.** `tasks()` in `src/native/tick/adapters.rs` adds up 21 result lists from `bob task reconcile -f json` and leaves out `grouped_task_sections`. The list is older than the epic. Only the summary is wrong; the pass itself does its work.

**Fix.** Count that list and add a test beside `tasks_summary_counts_gap_note_moves`. Check that a pass with nothing to regroup still says "no changes".

---

\## Bug

- **Location:** `src/native/tick/adapters.rs, tasks()`

Run a tasks pass where reconcile only regroups Tasks sections, so grouped_task_sections is the only non-empty list. On the Mac on 2026-12-26 at 15:40 EST the pass rewrote 118 notes (vault commit 73cc39e1a) and its summary was "no changes".

The tick receipt hides that notes were rewritten.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-18g: bob tick says \"no changes\" for a tasks pass that only regroups notes [open]"]
```
