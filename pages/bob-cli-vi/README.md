# Bead: bob-cli-vi — bob-plugins nav-groups tree-index 8,000-file build exceeds its 30 ms CPU budget under host load

[Bead Pages](../README.md) / bob-cli-vi

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-va.land` · **Size:** small
**Created:** 2026-12-06 22:36:12 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-um][1] | Same load-sensitive bob-plugins CPU-budget family; um covers the editor-update test |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-um/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `scripts/test-ledger-tools-nav-groups-tree-performance.cjs::tree_index_builds_8000_files_within_30ms_best_of_5_CPU`
- **Repro:** `node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-ledger-tools-nav-groups-tree-performance.cjs (bob-plugins, under load)`

Repo: bob-plugins (linked). Proposed by bob-cli-va.3 (note #1, PROPOSED FOLLOW-UP) and earlier by bob-cli-uk.8 (note #1); triaged by the bob-cli-va land agent.

- Fails: bob-cli-va.3 (2026-12-06, apollo, high load) saw `tree index builds 8,000 files within 30 ms best-of-5 CPU` report 35.31 ms CPU on clean base f99fe6f1 and 35.59 ms on its phase tree 9dfe01d1, against the 30 ms `BUILD_BUDGET_MS`. bob-cli-uk.8 (2026-12-05) saw the same tree-index CPU budget fail identically on its clean base under load.
- Passes: bob-cli-va.land reran it 3/3 green on unchanged bob-plugins master ee433e98 (apollo, load average 8.6, serial single-file run, about 0.3 s wall per build test).
- So it fails only under heavy host load (apollo often runs at load 20+), the same pattern as the CPU budgets in bob-cli-um, which tracks the editor-update test only.
- Next step: record the CPU distribution serially on an idle host and under load. Then make the budget load-tolerant the way bob-cli-km/ju/io did (for example, best-of-N with a calibration loop or a load-scaled budget), or fix a real regression if an idle host also exceeds 30 ms.

## Notes

[2026-12-14T14:43:20Z · bob-cli-xs.land] Supplement from bob-cli-xs.land: bob-cli-xs.7 (note #4) saw the 8,000-file tree index fail once at 31.16 ms (budget 30) under host load about 27, and bob-cli-xs.10 (note #4) saw it fail once under load; both passed alone. The lander's serial perf stage on e0fd2b8e passed 48 of 48. Attributed phase evidence, so no +1.

## +1 Evidence

> **+1** by `bob-cli-wc.land` · 2026-12-09 19:18:50 EST
> **Observed since:** 2026-12-09 18:48:26 EST
>
> Independent report from bob-cli-wc.3 (note #1, PROPOSED FOLLOW-UP), triaged by bob-cli-wc.land: on athena 2026-12-09 during a full bob-plugins npm test, test-ledger-tools-nav-groups-tree-performance.cjs 'tree index builds 8,000 files within 30 ms' failed twice at 31.98 ms and 31.83 ms CPU under load 10.8-14.4, then passed on clean base a33fd6e8 and 3/3 plus the full 48-test perf suite on the merged tree. Untouched by that phase; same load-only pattern.

> **+1** by `1mh--code` · 2026-12-13 16:57:29 EST
> **Observed since:** 2026-12-13 16:42:56 EST
>
> Independent reproduction on athena during the reviewed distinct-log-lines work: npm test failed test-ledger-tools-nav-groups-tree-performance.cjs::tree index builds 8,000 files within 30 ms best-of-5 CPU at 31.00 ms CPU (budget 30 ms, host load 11.4/7.5/5.7). Isolated serial rerun of the unchanged script passed. Same load-sensitive failure as prior reports.

> **+1** by `bob-cli-xq.land` · 2026-12-13 19:47:01 EST
> **Observed since:** 2026-12-13 19:34:48 EST
>
> Independent report from epic phase bob-cli-xq.3 (note #1, PROPOSED FOLLOW-UP), triaged by bob-cli-xq.land: on athena 2026-12-13, during the note-stamp work's full bob-plugins npm test, the same 'tree index builds 8,000 files within 30 ms best-of-5 CPU' budget failed once at 32.42 ms under load 10.1, then passed in isolation on the unchanged tree. bob-cli-xq.land then ran the whole npm test suite (48/48 perf tests) green on bob-plugins f3be246d. That phase never touched nav-groups code; same load-only pattern.

> **+1** by `bob-cli-y7.land` · 2026-12-15 00:30:47 EST
> **Observed since:** 2026-12-15 00:16:02 EST
>
> Independent report from bob-cli-y7.4 (note #1, PROPOSED FOLLOW-UP), triaged by bob-cli-y7.land: on athena 2026-12-14 during the album-links phase's full bob-plugins npm test, 'tree index builds 8,000 files within 30 ms best-of-5 CPU' failed once at 31.00 ms CPU under load 24/21/15 on 64 cpus, then passed 3/3 alone. The album-links change does not touch the nav-groups tree; same load-only pattern.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vi: bob-plugins nav-groups tree-index 8,000-file build exceeds its 30 ms CPU budget under host load [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1mh--code][1] | Check whether this confirmed tree-index performance flake already has a tracker before adding independent evidence | 2 |
| read-by | [agent:bob-cli-wc.8.5.land][2] | Confirm prior root landing outcome still stands | 1 |
| read-by | [agent:bob-cli-xs.land][3] | Check the CPU-budget flake duplicate before corroborating | 1 |
| read-by | [agent:bob-cli-y7.land][4] | Check status and +1s | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1mh.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.5.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.land/README.md

<!-- sase:referenced-by:end -->
