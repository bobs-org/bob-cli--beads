# Bead: bob-cli-pg — taskLinks keystroke p95 budget flakes in full npm test

[Bead Pages](../README.md) / bob-cli-pg

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-on.11.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-on.11.1.3.md) · **Size:** small
**Created:** 2026-11-22 16:16:07 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-3w][1] | Related load-sensitive per-keystroke timing assertion; this task tracks the separate taskLinks API p95 node. |
| related | [bead:bob-cli-rh][2] | Distinct taskLinks timing node; compare methodology without merging scopes |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-3w/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-rh/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `scripts/test-block-id-prompt-task-links-api-performance.cjs::api.taskLinks keystroke-to-rows p95 takes at most 12 ms over 5,000 tasks`
- **Repro:** `npm test`

Observed 1/1 full npm test failures: the keystroke p95 measured 14.1 ms against a 12 ms budget. Reran the unchanged test serially with node --test --test-concurrency=1 scripts/test-block-id-prompt-task-links-api-performance.cjs: 4/4 passed, and the failed case measured 6.44 ms. Observed failure rate is 1/2 runs; it has failed in the full-suite run and passed in the focused serial rerun. Neither the taskLinks source nor this performance test changed in the merge.

## Notes

[2026-11-22T21:25:04Z · bob-cli-on.11.1.3] Additional unchanged-tree result: a second full npm test run passed (exit 0, including all 17 performance tests). Observed rate is now 1 failure in 2 full-suite runs and 0 failures in 1 focused serial run (4/4 tests, p95 6.44 ms).

[2026-11-23T02:07:10Z · bob-cli-pf.1.1.land] Landing triage (bob-cli-pf.1.1 lander, 2026-11-23): bob-cli-pf.1.1.2 note #1 PROPOSED FOLLOW-UP reports test-block-id-prompt-task-links-api-performance.cjs p95 at 16 ms against the 12 ms budget in full npm test, passing in isolation on the phase tree and clean base. bob-cli-pf.1.1.1 note #1 also saw the taskLinks typed-keystroke p95 at 12.0 ms on clean base 394633fb. Same node as this task; attributed phase evidence, not a lander reproduction, so no +1 and no new task.

[2026-12-03T20:23:23Z · bob-cli-s9.15.1.land] bob-cli-s9.15.1 landing triage: bob-cli-s9.15.1.5 note #1 PROPOSED FOLLOW-UP saw this node at 13.30 ms p95 vs 12 ms during the link-marks phase's full test:perf run; that epic never changed block-id-prompt. The lander's own unchanged-tree reruns on bob-plugins e8ec152d (Node 22.14.0, load ~21) passed 4/4 twice. Attributed phase evidence, not a lander reproduction, so no +1 and no new task.

[2026-12-09T14:31:50Z · bob-cli-w4.land] Landing triage from bob-cli-w4.1 note #1: on bob-plugins 7209b9eb the phase reported api.taskLinks session-open 53.3 ms > 50 ms and typed-keystroke p95 12.0 ms > 12 ms during npm test perf on loaded apollo. This is the same API performance gate and thresholds already reported here, and the w4 commits change only Album Schema Card paths. Attributed phase evidence, not a fresh lander reproduction; no duplicate task and no extra +1.

## +1 Evidence

> **+1** by `bob-cli-pf.4.1.land` · 2026-11-23 03:05:47 EST
> **Observed since:** 2026-11-23 02:52:29 EST
>
> Epic bob-cli-pf.4.1.6 full bob-plugins npm test on apollo failed the taskLinks keystroke p95 budget at 12.21 ms vs 12 ms; the exact case passed rerun alone; the phase touched no task-links code (pf.4.1.6 note #1).

> **+1** by `bob-cli-pf.5.1.land` · 2026-11-23 20:23:37 EST
> **Observed since:** 2026-11-23 20:08:57 EST
>
> bob-cli-pf.5.1 landing triage: pf.5.1.2 note #2 saw taskLinks typed p95 12.00ms vs 12ms budget during full npm test on a property-editor-only tree; an isolated serial rerun passed at 11.00ms.

> **+1** by `bob-cli-qp.3` · 2026-11-26 15:14:41 EST
> **Observed since:** 2026-11-26 14:26:25 EST
>
> Independent reproduction on 2026-11-26 during the bob-plugins npm test gate: the full run failed the taskLinks keystroke p95 at 12.0 ms vs 12 ms, typed-keystroke p95 at 16.9 ms vs 12 ms, and session open at 54.8 ms vs 50 ms. The unchanged focused serial rerun passed keystroke p95 at 10.57 ms and typed p95 at 10.00 ms, while session open still measured 51.99 ms. This independently confirms the existing load-sensitive taskLinks timing report; this repair changed no taskLinks code.

> **+1** by `bob-cli-qq.10.land` · 2026-11-27 18:04:30 EST
> **Observed since:** 2026-11-27 17:48:31 EST
>
> bob-cli-qq.10 landing (proposed by bob-cli-qq.10.1 note #2 and bob-cli-qq.10.2 note #4): on bob-plugins master f35848b4, an isolated run of node --test scripts/test-block-id-prompt-task-links-api-performance.cjs failed 2/4 (session open > 50 ms and typed-keystroke p95 > 12 ms) while apollo carried other agents' load; neither cabinets phase touched taskLinks code.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-pg: taskLinks keystroke p95 budget flakes in full npm test [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1f9--code][1] | Check whether recent taskLinks timing work is the same underlying test flake | 1 |
| read-by | [agent:bob-cli-pf.5.1.2][2] | Cite tracker for taskLinks p95 flake | 1 |
| read-by | [agent:bob-cli-pf.5.1.land][3] | Triage pf.5.1 flaky-test follow-ups against existing tracking beads | 1 |
| read-by | [agent:bob-cli-qi.land--g][4] | Compare the full-suite viewport performance flake against existing task-link performance reports | 2 |
| read-by | [agent:bob-cli-qp.3][5] | Compare the prior taskLinks performance flake report with this reproducible gate failure | 1 |
| read-by | [agent:bob-cli-qq.10.land][6] | Candidate duplicate for taskLinks p95 flake follow-up | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1f9.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pf.5.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pf.5.1.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-qi.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-qp.3/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-qq.10.land/README.md

<!-- sase:referenced-by:end -->
