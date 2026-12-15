# Bead: bob-cli-nw — keep-moving-marks KT1–KT8 1500-resident count 1000 ms wall-clock bound flakes under full npm test load

[Bead Pages](../README.md) / bob-cli-nw

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-nh.7.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-nh.7.1.land.md) · **Size:** small
**Created:** 2026-11-20 08:56:11 EST · **Closed:** 2026-11-27 10:08:22 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ki][1] | Same single-sample wall-clock pattern on the keep-moving-marks surface node |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ki/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `scripts/test-ledger-tools-keep-moving-marks.cjs::KT1–KT8_tooltip_accessible_element_config_cache_and_bounded_counting`
- **Repro:** `npm test; node --test scripts/test-ledger-tools-keep-moving-marks.cjs`

Observed during the bob-cli-nh.7.1 intention-card landing on bob-plugins b1a655a plus uncommitted intention-card changes (none touch keep-moving marks). Full `npm test` (default parallel node --test, ~2150% CPU) failed this node once in two full runs: assertion `elapsed < 1000` at scripts/test-ledger-tools-keep-moving-marks.cjs:300 reported "1500 resident count took 1528.8 ms" (test duration 1857 ms). The first full run passed it. Running the file alone passed 6/6 tests three times in a row. Root cause looks like a single performance.now wall-clock sample with a 1000 ms bound that parallel suite load exceeds; the functional count assertion (large.count === residents.length) passed. Fail rate: 1 of 2 full parallel runs, 0 of 3 serial file runs. Stabilize the timing check without weakening the bounded-counting contract or blindly raising the budget (compare bob-cli-ki, bob-cli-io, bob-cli-km).

## Notes

[2026-11-27T15:08:22Z · 1h4] Triage 2026-11-27: bob-plugins abbac5ac changed the KT1-KT8 1500-resident count to cpuTimeMs (keep-moving-marks.cjs:296-300); the last +1 (11-21) predates it.

## +1 Evidence

> **+1** by `1el--code` · 2026-11-20 10:41:22 EST
> **Observed since:** 2026-11-20 09:46:28 EST
>
> Repro 2026-11-20 on bob-plugins f381abc + picker score-first change (ledger-tools untouched): full npm test at load avg ~180 failed KT1–KT8 with '1500 resident count took 1502.8 ms'; passes 3/3 in isolation.

> **+1** by `bob-cli-oj.5.1.land` · 2026-11-21 16:08:48 EST
> **Observed since:** 2026-11-21 16:00:07 EST
>
> bob-cli-oj.5.1 landing triage: bob-cli-oj.5.1.3 saw scripts/test-ledger-tools-keep-moving-marks.cjs:236 (KT1-KT8 1500-resident count took 2141 ms) fail only in the parallel full npm test on bob-plugins 63e2f64+record-rail; the file passed in isolation.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-nw: keep-moving-marks KT1–KT8 1500-resident count 1000 ms wall-clock bound flakes under full npm test load [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-oj.7][1] | Identify which existing task beads track the gate failures I hit (timing flake, docs budgets, yaml-done-returns) so I cite them | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-oj.7/README.md

<!-- sase:referenced-by:end -->
