# Bead: bob-cli-zp — Snapshot sheet numbers on the 76-record blog album take 420-640 ms against the 300 ms budget

[Bead Pages](../README.md) / bob-cli-zp

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-z0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.land/README.md) · **Size:** large
**Created:** 2026-12-16 08:19:44 EST

## Description

\## Bug

- **Location:** `bob snapshots keep NOTE preview (capture_source_set with -C -U projection) as called by the bob-ledger-tools Snapshot sheet (241tnc/241ts)`

Proposed by bob-cli-z0.16 (note #5, perf half) and bob-cli-z0.10 (note #2), triaged by the bob-cli-z0 land agent. In real Obsidian, gs on the verified 76-record blog bundle (with 1,500 other references) took 637/422/522 ms to be ready for first print, after a sibling edit, and after an in-scope edit. 12 opens gave first layout/numbers 27/431 ms, worst warm 6/412 ms. Earlier, z0.8 measured a 554 ms album preview p95 on ~/bob. Profile the keep preview: the -U projection dominated capture before z0.8's fixes. Also time `bob snapshots diff sase_blog_zettel` (record-level engine) now that the live album has kept versions, since no budget row exists for it yet.

The sheet's numbers arrive visibly late on the largest album. Smaller notes meet the budget (ordinary 26/47 ms, prose 30/95 ms).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-zp: Snapshot sheet numbers on the 76-record blog album take 420-640 ms against the 300 ms budget [open]"]
```
