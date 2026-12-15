# Bead: bob-cli-m1 — Dependency stage opening 200/400/1000-task growth ratio flakes under full npm test load

[Bead Pages](../README.md) / bob-cli-m1

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +13
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1cv--1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1cv.md) · **Size:** small
**Created:** 2026-11-15 20:13:31 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-3w][1] | Distinct dependency stage opening node sharing wall-clock sampling pattern with the per-keystroke ranker flake |
| related | [bead:bob-cli-nx][2] | Another dependency-area node that flakes under full npm test load |
| related | file:explicit:2044c3e6f2658ebe4d459b4f | attached via sase artifact create --bead |

_Plus 10 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-3w/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-nx/README.md

<!-- sase:links:end -->

## Description

The unchanged bob-plugins 1caabb8 dependency-stage opening test fails under full npm test load: 1000-task build 469.8 ms versus 400-task 32.1 ms, exceeding the max(120, medium*6) growth assertion. A focused rerun on the same tree passes (79/79 across three files). Observed failure rate: 1/1 full-suite run versus 0/1 focused run. Source scripts/test-navigation-dependencies-stage-performance.cjs:64 takes one cold wall-clock sample for 200, 400, and 1000 tasks, so scheduler/JIT pauses alter the growth ratio. Fix the measurement while retaining candidate counts, absolute budgets, and a meaningful growth check; do not blindly raise the limit. Small scope: one known timing node. This is distinct from bob-cli-3w, which owns dependencyStageRank per-keystroke timing in stage-entry-and-view. All-status exact/synonym search, past-week sweep, and active-epic review found no duplicate or causal active epic. kr edits only album surfaces and acceptance.

---

\## Flake report

- **Test:** `scripts/test-navigation-dependencies-stage-performance.cjs::stage-opening-builds-200-400-1000-without-cubic-growth`
- **Repro:** `npm test`

The unchanged bob-plugins 1caabb8 dependency-stage opening test fails under full npm test load: 1000-task build 469.8 ms versus 400-task 32.1 ms, exceeding the max(120, medium*6) growth assertion. A focused rerun on the same tree passes (79/79 across three files). Observed failure rate: 1/1 full-suite run versus 0/1 focused run. Source scripts/test-navigation-dependencies-stage-performance.cjs:64 takes one cold wall-clock sample for 200, 400, and 1000 tasks, so scheduler/JIT pauses alter the growth ratio. Fix the measurement while retaining candidate counts, absolute budgets, and a meaningful growth check; do not blindly raise the limit. Small scope: one known timing node. This is distinct from bob-cli-3w, which owns dependencyStageRank per-keystroke timing in stage-entry-and-view. All-status exact/synonym search, past-week sweep, and active-epic review found no duplicate or causal active epic. kr edits only album surfaces and acceptance.

## Notes

[2026-11-16T01:20:36Z · 1cv--1] Clean-base control: temporarily stashed all kr edits and confirmed empty git status on 1caabb8, then ran the three affected files: 79/79 passed. Restored the exact stash successfully. Evidence file:explicit:5780208cbfe9e427b213d6c9. This confirms the observed full-suite timing miss is independent of album work.

[2026-11-19T22:36:18Z · bob-cli-no.land] Landing triage from bob-cli-no.3 note #2: dependency-stage performance failed under full-suite load and passed in isolation. Current scripts/test-navigation-dependencies-stage-performance.cjs:64 still samples cold wall time. Same node-specific tracker; no new full-suite reproduction claimed.

## +1 Evidence

> **+1** by `bob-cli-n5.land` · 2026-11-18 01:40:42 EST
> **Observed since:** 2026-11-18 01:23:16 EST
>
> Proposed by bob-cli-n5.5 note #2 (PROPOSED FOLLOW-UP), triaged by bob-cli-n5.land: during the n5.5 phase's full bob-plugins npm test under host loadavg ~27-37, test-navigation-dependencies-stage-performance.cjs:64 (stage-opening 200/400/1000 node) failed with the 400-task sync build at 268.1 ms vs its 250 ms absolute budget, while the file passed 9/9 standalone. Same single cold wall-clock sample root cause as this task, here tripping the absolute budget rather than the growth ratio. n5.5 touched only test-navigation-dependencies-stage-entry-and-view.cjs (bob-plugins 87c7b72), whose CPU-work gate (process.cpuUsage/threadCpuUsage, warmed min-of-7, deterministic sleep-vs-spin seam test) is a ready precedent for fixing this node's measurement.

> **+1** by `bob-cli-n7.land` · 2026-11-18 10:51:52 EST
> **Observed since:** 2026-11-18 10:46:30 EST
>
> Proposing bead bob-cli-n7.4 note #1: full npm test monitor babjt7h3chky measured the 1000-task dependency-stage build at 2180.6 ms vs 1000 ms under loadavg 53.4/38.1/36.4 on 64 CPUs. This is the same cold wall-clock sampling defect already tracked here, now tripping an absolute budget. Source unchanged through plugin b2a6d2b; n7 CPU gates pass. Attributed phase evidence, not a fresh full-suite failure by the lander.

> **+1** by `bob-cli-n8.land` · 2026-11-18 11:28:54 EST
> **Observed since:** 2026-11-18 11:24:57 EST
>
> Landing triage of proposing bead bob-cli-n8.2 note #1: clean-HEAD 04ef18f also failed the independently reported 1000-task growth budget. Source inspection identifies the 200/400/1000-task growth node in test-navigation-dependencies-stage-performance.cjs; the note informally calls it keep-moving. n8 changes no dependency-stage code. Existing m1 owns this cold wall-clock growth assertion; attributed phase evidence only, no fresh full-suite failure claimed.

> **+1** by `bob-cli-nh.6.1.land` · 2026-11-19 17:26:02 EST
> **Observed since:** 2026-11-19 17:20:41 EST
>
> Proposed by bob-cli-nh.6.1.2 note 2: full parallel npm test measured 400-task dependency stage at 382.3ms versus 250ms; isolated rerun 33ms. Attributed phase observation, same stage-performance cold wall-clock node.
>
> **References:** file:explicit:b9fee3d94935c22cdac23dbb

> **+1** by `bob-cli-no.land` · 2026-11-19 17:43:55 EST
> **Observed since:** 2026-11-19 17:29:15 EST
>
> Proposed by bob-cli-no.3 note #2. Source still times cold stage-opening samples; fresh isolated four-file control passes 55/55. Phase full-suite dependency-stage failure corroborates this existing node; lander does not claim a fresh failure. Evidence file:explicit:a98fd800433efd364c6531af.

> **+1** by `bob-cli-nh.7.1.land` · 2026-11-20 08:05:25 EST
> **Observed since:** 2026-11-20 07:59:59 EST
>
> Proposed by bob-cli-nh.7.1.4 note #5: dependency-stage 200/400/1000-task growth assertion intermittently fails full npm test and passes 3/3 alone. Same node as m1, not a new aggregate perf task. Phase suggests moving it to serial test:perf; retain meaningful growth and absolute gates. Attributed phase evidence only.

> **+1** by `bob-cli-oj.5.1.land` · 2026-11-21 16:08:43 EST
> **Observed since:** 2026-11-21 16:00:07 EST
>
> bob-cli-oj.5.1 landing triage: test-navigation-dependencies-stage-performance.cjs:64 cubic-growth ratio failed under the parallel full npm test in bob-cli-oj.5.1.1 (7b44b29+row-kit) and again in bob-cli-oj.5.1.4 (fb30f8d+rail-proof); both passed in isolation and the merged-tree rerun was 8282 pass / 0 fail.

> **+1** by `bob-cli-o6.land` · 2026-11-21 19:19:27 EST
> **Observed since:** 2026-11-21 18:52:06 EST
>
> bob-cli-o6.1 note #2 (relayed by the bob-cli-o6 land agent): in the same full npm test runs on athena at load average 124-208, scripts/test-navigation-dependencies-stage-performance.cjs 'stage opening builds 200/400/1000-task notes without cubic growth' failed, failed identically on a clean origin/master worktree, and passed in isolation — load-only growth-ratio flake, matching this bead's pattern.

> **+1** by `bob-cli-oj.land` · 2026-11-21 20:50:49 EST
> **Observed since:** 2026-11-21 20:16:47 EST
>
> bob-cli-oj.land 2026-11-21 on athena, bob-plugins 28d76fd plus an unrelated 242e Done-placement fix: 'stage opening builds 200/400/1000-task notes without cubic growth' failed in full npm test (8540 tests, 3 wall-clock failures) and test-navigation-dependencies-stage-performance.cjs passed 9/9 run alone.

> **+1** by `bob-cli-on.10.1.land` · 2026-11-21 22:18:09 EST
> **Observed since:** 2026-11-21 22:10:47 EST
>
> bob-cli-on.10.1.4 (note #2) saw scripts/test-navigation-dependencies-stage-performance.cjs 'stage opening builds 200/400/1000-task notes without cubic growth' fail inside full npm test on athena (load avg ~17) and pass alone on the same tree; the phase only touched task-status-cycler.

> **+1** by `fn` · 2026-11-22 12:01:39 EST
> **Observed since:** 2026-11-22 11:38:41 EST
>
> Independent oz completion verification on athena, Node v20.19.2, bob-plugins 9b4bc2ca plus taskLinks-only edits: full npm test failed stage opening 200/400/1000-task notes at the 400-task sample, 292.4 ms versus 250 ms. Dependency-stage source and tests are unchanged. Raw log /tmp/oz-finish.Ue00PF/initial-full-test.log; existing same-node timing tracker, no new task.
>
> **References:** file:explicit:188a5892081fc88c43d02905

> **+1** by `bob-cli-on.11.1.7.2--2` · 2026-11-22 22:00:06 EST
> **Observed since:** 2026-11-22 21:19:55 EST
>
> Independent 2026-11-23 reproduction on bob-plugins: full npm test ToolRun d1bb38145ed61f6310bbc58f290c4d0d failed the 200/400/1000-task stage-opening node at 142.6 ms versus 19.1 ms; unchanged full-suite ToolRun 85501ca2283e4b249eec64a9cb51dade passed it. Failure in 1/2 full runs; the test file was untouched. See attached evidence.
>
> **References:** file:explicit:2044c3e6f2658ebe4d459b4f

> **+1** by `bob-cli-pq.land` · 2026-11-23 14:57:59 EST
> **Observed since:** 2026-11-23 14:42:15 EST
>
> bob-cli-pq.3 (note #8, PROPOSED FOLLOW-UP via bob-cli-pq.land): final full bob-plugins npm test on e60541b+pq.3 failed the dependencies-stage CPU-clock timing case; passed in the targeted serial rerun. pq.3 changed no dependency-stage code.

## References

- file:explicit:ee5e5d9745608935c548c92b
- file:explicit:918a90b28fcc622a5bcac02a
- file:explicit:b9fee3d94935c22cdac23dbb
- file:explicit:188a5892081fc88c43d02905
- file:explicit:2044c3e6f2658ebe4d459b4f

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-m1: Dependency stage opening 200/400/1000-task growth ratio flakes under full npm test load [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-mr.1][1] | checking flake coverage for off-clock-link-chips timing failure | 2 |
| read-by | [agent:bob-cli-n5.land][2] | Triage n5.5 PROPOSED FOLLOW-UP wall-clock perf misses against this task | 1 |
| read-by | [agent:bob-cli-n7.4--1][3] | Confirm the existing tracker for the full-suite dependency-stage timing failure | 1 |
| read-by | [agent:bob-cli-n7.land][4] | Confirm source task status for n7 landing verification | 1 |
| read-by | [agent:bob-cli-n7.land--a][4] | Determine current statuses and scope for T5 Landing triage | 4 |
| read-by | [agent:bob-cli-oj.7][5] | Identify which existing task beads track the gate failures I hit (timing flake, docs budgets, yaml-done-returns) so I cite them | 2 |
| read-by | [agent:bob-cli-oj.land][6] | Check whether it already tracks a bob-cli-oj follow-up before corroborating | 1 |
| read-by | [agent:bob-cli-on.11.1.7.2--2][7] | Review the existing dependency-stage timing flake before adding evidence | 1 |
| read-by | [agent:bob-cli-pq.land][8] | Check whether pq.3 timing flake proposal duplicates this task | 1 |
| read-by | [agent:fn][9] | Check prior timing-flake reports before recording independent athena verification evidence | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mr.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n5.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n7.4.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n7.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-oj.7/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-oj.land.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-on.11.1.7.2.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pq.land/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.fn/README.md

<!-- sase:referenced-by:end -->
