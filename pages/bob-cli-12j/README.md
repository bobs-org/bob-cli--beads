# Bead: bob-cli-12j — Capture rescans the whole vault for every dependency edge, so drafts with about eight vault edges miss the 150 ms preview budget

[Bead Pages](../README.md) / bob-cli-12j

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-11x.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.land/README.md) · **Size:** medium
**Created:** 2026-12-22 05:45:35 EST

## Description

\## Bug

- **Location:** ``src/native/capture/dependencies.rs` `DependencyGraph::build`, called once per vault edge from `plan_existing_task_dependencies` and `plan_new_task_dependencies`, and again from `relations.rs` (tie check) and `link_guard.rs`
`

On a scratch vault of 274 notes and about 3,500 tasks, run a release build of
`bob capture --dry-run -f json` on eight ordinary items that each wait on a different
vault task (`Thing 0 @work^w0 &area_0:t0x0`, and so on). Measured on athena over 30 runs:

| Draft | p50 | p95 |
| --- | --- | --- |
| 8 items, no edges | 10.5 ms | 11.3 ms |
| 8 new items, 7 draft-only edges | 30.5 ms | 35.3 ms |
| 5-task project draft with one vault edge | 108.3 ms | 120.1 ms |
| 8 items, 8 vault edges | 165.7 ms | 175.9 ms |

Root cause: once one edge names a vault task, every later edge calls
`DependencyGraph::build`. It clones the cached vault snapshot, overlays the staged notes,
and scans every note again. That costs about 20 ms per edge. The notes are read from disk
only once, so the snapshot cache from bob-cli-11x.2 does not remove this cost.


Drafts with about seven or more vault edges miss the 150 ms settled-preview budget in
`decisions:capture-keystrokes-have-latency-budgets`. Ordinary items are affected as much
as project bullets. A likely fix is one graph per capture that rescans only the notes
staged since the last edge.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-12j: Capture rescans the whole vault for every dependency edge, so drafts with about eight vault edges miss the 150 ms preview budget [open]"]
```
