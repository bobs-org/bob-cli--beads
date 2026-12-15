# Bead: bob-cli-u8 — Close the remaining warm-scan gap for walks, refs, and task reconcile

[Bead Pages](../README.md) / bob-cli-u8

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.land.md) · **Size:** large
**Created:** 2026-12-04 03:50:33 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-tg][1] | Capture keystroke lanes (capture-related, [[ picker) are tracked there; this task covers walks/refs/reconcile scans |
| related | [bead:bob-cli-ua][2] | logs list rides the separate log-history cache that task fixes |
| related | [bead:bob-cli-vn][3] | Avoiding redundant ref list refresh complements the warm read-lane work |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tg/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ua/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vn/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Several read-only scanning commands still miss the "several times faster when warm" goal of epic bob-cli-s9 after its shared vault cache landed. Bring the slowest interactive scans closer to the stat-walk floor by attacking the residual post-load cost each command still pays, without caching Today, lanes, or derived statuses (decisions:today-is-read-from-the-ledger, decisions:task-lanes-are-sticky, decisions:task-status-is-derived).

Evidence (proposed by bob-cli-s9.18 note #5; per-command attribution from bob-cli-s9.10 note #4; report file:explicit:00ca4858749a729504962b97). Warm master 410ab8984 vs the s9 base 866003139 on athena, median ms (5 runs + 2 warmups, private per-binary cache, release builds via scripts/dev/bench_scans):
- walks 460 -> 378 (1.22x): review/lane post-load work.
- refs 556 -> 502 (1.11x): lineage, uniqueness, optional git dates.
- task reconcile --dry-run 4821 -> 3568 (1.35x): parse is ~5%; the rest is captured read-set I/O.
- capture-pomodoros 126 -> 117 (1.09x): near the process + inventory floor.
- logs 54 -> 47 (1.16x): specialized log-history cache.
Mac (installed d1418cf1) vs the s9.1 Mac baseline: walks 434 -> 296, refs 553 -> 411, task-reconcile 3651 -> 2545, capture-pomodoros 115 -> 116.

First step: profile walks, refs, and task reconcile on a release build (athena, plus the Mac over ssh when reachable) and attribute the remaining time by stage before choosing changes; report before/after with bench_scans median/p95 and keep byte-identical output.


Not caused by bob-cli-s9: these costs predate the epic, and the epic made each command faster rather than slower. Its plan's acceptance phase was scoped to record any command that missed its target as a follow-up, not to keep optimizing, and the epic is closing. Distinct from bob-cli-tg (capture keystroke lanes such as capture-related) and from the stats/periods regression, which the epic itself fixes.

## References

- file:explicit:00ca4858749a729504962b97

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-u8: Close the remaining warm-scan gap for walks, refs, and task reconcile [ready]"]
```
