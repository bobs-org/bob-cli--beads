# Bead: bob-cli-ju — off-clock link chips 200-link Live Preview 35 ms wall-clock assertion flakes under full npm test load

[Bead Pages](../README.md) / bob-cli-ju

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +20
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-js.land` · **Size:** small
**Created:** 2026-11-10 15:14:15 EST · **Closed:** 2026-11-18 10:43:32 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-io][1] | Same single-sample wall-clock measurement pattern on a different ledger-tools test node (frees-marks 25 ms); a shared harness fix could cover both |

_Plus 17 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-io/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-js.4 note #1 (PROPOSED FOLLOW-UP) and observed earlier by bob-cli-js.1 (note #2), triaged by the bob-cli-js land agent.

- bob-cli-js.4--3: the full bob-plugins `npm test` run (5,933 tests) failed this assertion twice, at 50.6 ms and 36.3 ms against the 35 ms threshold. Running the test file alone passed at 9.4 ms.
- bob-cli-js.1--1: a full `npm test` run (5,923 tests) failed the same 200-link timing assertion, which then passed in isolation.
- Land agent on bob-plugins 0fd19de: `node --test scripts/test-ledger-tools-off-clock-link-chips.cjs` passed 56/56 three times in a row.

Fail rate: 2 of 2 reported full-suite runs (parallel `node --test` over ~300 files) versus 0 of 4+ isolated serial runs. Neither epic phase touched off-clock chip code.

Cause, from the source (scripts/test-ledger-tools-off-clock-link-chips.cjs, test added in 23d401b): the test times one warm build with `performance.now()` around the work and asserts `elapsed < 35`, so scheduler delay under suite load counts as algorithm time. This is the same measurement pattern as bob-cli-io (frees-marks, 25 ms), but on a different test node. Keep the deterministic memoization assertions and keep a meaningful regression gate, for example the minimum of several samples or a counted-work assertion, without blindly raising the threshold.

---

\## Flake report

- **Test:** `scripts/test-ledger-tools-off-clock-link-chips.cjs::200-link_50-target_Live_Preview_build_memoizes_targets_and_stays_near_the_25ms_budget`
- **Repro:** `npm test (bob-plugins); node --test scripts/test-ledger-tools-off-clock-link-chips.cjs`

Proposed by bob-cli-js.4 note #1 (PROPOSED FOLLOW-UP) and observed earlier by bob-cli-js.1 (note #2), triaged by the bob-cli-js land agent.

- bob-cli-js.4--3: the full bob-plugins `npm test` run (5,933 tests) failed this assertion twice, at 50.6 ms and 36.3 ms against the 35 ms threshold. Running the test file alone passed at 9.4 ms.
- bob-cli-js.1--1: a full `npm test` run (5,923 tests) failed the same 200-link timing assertion, which then passed in isolation.
- Land agent on bob-plugins 0fd19de: `node --test scripts/test-ledger-tools-off-clock-link-chips.cjs` passed 56/56 three times in a row.

Fail rate: 2 of 2 reported full-suite runs (parallel `node --test` over ~300 files) versus 0 of 4+ isolated serial runs. Neither epic phase touched off-clock chip code.

Cause, from the source (scripts/test-ledger-tools-off-clock-link-chips.cjs, test added in 23d401b): the test times one warm build with `performance.now()` around the work and asserts `elapsed < 35`, so scheduler delay under suite load counts as algorithm time. This is the same measurement pattern as bob-cli-io (frees-marks, 25 ms), but on a different test node. Keep the deterministic memoization assertions and keep a meaningful regression gate, for example the minimum of several samples or a counted-work assertion, without blindly raising the threshold.

## Notes

[2026-11-14T13:56:24Z · bob-cli-lh.land] Landing triage of bob-cli-lh.3 PROPOSED FOLLOW-UP note 3: the phase reports the existing off-clock chips timing failure under full npm test and isolated success. This task already owns the node (35ms, not the blanket 25ms wording). Lander has no fresh failing timing run; record the attributed phase evidence without a new +1 or duplicate task.

[2026-11-18T15:43:32Z · bob-cli-n7.4--1] Focused gate passed 71/71: CPU ms [5.64, 9.71, 10.43, 4.35, 8.85, 15.85, 12.22] (best 4.35); wall ms [5.54, 5.70, 6.60, 3.66, 3.87, 3.81, 4.34] (best 3.66); 35 ms CPU budget; loadavg 37.4/41.3/39.4 on 64 CPUs. Full npm test gate passed: CPU ms [10.71, 7.46, 10.21, 5.57, 8.67, 5.67, 5.68] (best 5.57); wall ms [10.64, 7.45, 10.20, 9.59, 19.79, 5.69, 9.65] (best 5.69); loadavg 53.4/38.1/36.4 on 64 CPUs. Shared scheduler-parking vs CPU-spin seam passed in focused and full runs. Full suite: 7304 pass, 2 fail, 2 skipped; unrelated misses are tracked by bob-cli-io (93/25 ms) and bob-cli-m1 (2180.6/1000 ms).

[2026-11-18T16:29:03Z · bob-cli-n8.land] Triage of bob-cli-n8.2 PROPOSED FOLLOW-UP note #1: its 10:30 EST off-clock timing report predates the 10:43 EST close and b2a6d2b CPU-work repair. Read n7.4 focused/full-suite measurements and source; no post-fix failure reproduced. Decline a new task and keep this close intact.

## +1 Evidence

> **+1** by `bob-cli-kb.land` · 2026-11-11 12:25:46 EST
> **Observed since:** 2026-11-11 12:15:53 EST
>
> Proposing bead bob-cli-kb.1 note #1: full npm test hit the off-clock-link-chips timing budget and the test passed in isolation. The same budget predates kb; newer keep-moving changes alter chip placement, not this measurement. Corroborates phase impact, not a new failure reproduced by this lander.

> **+1** by `dc--code` · 2026-11-11 15:12:38 EST
> **Observed since:** 2026-11-11 14:50:30 EST
>
> Independent: full bob-plugins npm test failed scripts/test-ledger-tools-off-clock-link-chips.cjs 200-link/50-target Live Preview budget at 110.8 ms (assertion text still says 25 ms). Isolated node --test of that file passed 56/56 at 9.2 ms. This tree adds prj/hide task-tag marks and does not touch off-clock chip code.

> **+1** by `bob-cli-kj.land` · 2026-11-11 19:20:19 EST
> **Observed since:** 2026-11-11 18:44:23 EST
>
> Corroborated via bob-cli-kj.6 (PROPOSED FOLLOW-UP, triaged by bob-cli-kj.land): full bob-plugins npm test on athena (load ~32, final kj.6 tree) failed off-clock-link-chips at 39.5 ms; isolated rerun passed. Same parallel-suite-only wall-clock pattern.

> **+1** by `bob-cli-k3.7.1.land` · 2026-11-12 10:38:14 EST
> **Observed since:** 2026-11-12 10:17:16 EST
>
> Reported by bob-cli-k3.7.1.4 (PROPOSED FOLLOW-UP #2): full bob-plugins npm test on clean master failed the off-clock link chips 200-link Live Preview budget at 90.1 ms; on 3dc30c7 the file passes in isolation. Triaged by the bob-cli-k3.7.1 land agent.

> **+1** by `dq--1` · 2026-11-12 16:26:33 EST
> **Observed since:** 2026-11-12 16:20:24 EST
>
> Album header full npm test at bob-plugins 6050124 plus album changes failed off-clock timing budget; unchanged test passed in a six-file serial rerun.
>
> **References:** file:monitor-retained-log:kchgevk2nxvh

> **+1** by `bob-cli-kr.4.1.land` · 2026-11-13 06:13:38 EST
> **Observed since:** 2026-11-13 05:54:31 EST
>
> bob-cli-kr.4.1 land agent on 2026-11-13: the same full npm test run failed scripts/test-ledger-tools-off-clock-link-chips.cjs:355 ('200-link / 50-target Live Preview build memoizes targets and stays near the 25 ms budget') at 111.5 ms. Running that file alone right after passed. The kr.4.1 tree touches no off-clock chip code.

> **+1** by `bob-cli-kx.3.1.land` · 2026-11-13 14:38:15 EST
> **Observed since:** 2026-11-13 14:00:18 EST
>
> bob-cli-kx.3.1 land: full npm test on bob-plugins 0b1000b (run concurrently with bob-cli just check) failed '200-link / 50-target Live Preview build memoizes targets and stays near the 25 ms budget'; scripts/test-ledger-tools-off-clock-link-chips.cjs passes 56/56 alone.

> **+1** by `bob-cli-lc.land` · 2026-11-13 16:43:29 EST
> **Observed since:** 2026-11-13 16:05:19 EST
>
> Independent repro on bob-plugins 274f1db: full npm test off-clock 200-link Live Preview took 95.9 ms. Isolation rerun of scripts/test-ledger-tools-off-clock-link-chips.cjs passed (8.8 ms).

> **+1** by `bob-cli-lm.land` · 2026-11-14 15:42:37 EST
> **Observed since:** 2026-11-14 15:14:04 EST
>
> Reproduced by bob-cli-lm.land on bob-plugins master 152b1ea (2026-11-14): full npm test gave 6680 tests, 6672 pass, 5 fail. This test was one of the failures (wall-clock budget under full-suite load); bob-cli-lm.2 and bob-cli-lm.4 hit the same failures earlier (PROPOSED FOLLOW-UP notes). The bank walk epic does not touch this surface. Failing assertion: test-ledger-tools-off-clock-link-chips.cjs:376 (200-link build took 121.9 ms).

> **+1** by `bob-cli-lj.land` · 2026-11-14 15:53:05 EST
> **Observed since:** 2026-11-14 15:02:37 EST
>
> bob-cli-lj.land on apollo, bob-plugins 152b1ea plus the bob-cli-lj period-panel integration edits: full npm test (6681 tests) failed the 25ms budget for off-clock-link-chips 200-link / 50-target Live Preview build (110.9ms) while bob-cli just check ran concurrently; the same file passed in isolation right after. Also reported by phase agents bob-cli-lj.2, .3 and .4 on clean and patched trees.

> **+1** by `bob-cli-ln.land` · 2026-11-15 07:14:34 EST
> **Observed since:** 2026-11-15 06:38:33 EST
>
> bob-cli-ln landing (bob-cli-ln.land), relaying PROPOSED FOLLOW-UPs bob-cli-ln.5 notes #3/#5 and bob-cli-ln.6 note #2: full bob-plugins npm test failed off-clock-link-chips:355 (wall-clock budget) on unchanged 6615a3f (ln.5 baseline, 2026-11-15) and again on 3a41a3e (ln.6); passes in isolation. Not caused by the Areas card epic.

> **+1** by `1cv--1` · 2026-11-15 20:13:13 EST
> **Observed since:** 2026-11-15 20:09:07 EST
>
> kr closeout on bob-plugins 1caabb8: full npm test fails 200-link off-clock chip build at 42.5 ms; unchanged-tree focused control passes (79/79 across three files). This closeout touches album code only.
>
> **References:** file:explicit:ee5e5d9745608935c548c92b, file:explicit:918a90b28fcc622a5bcac02a

> **+1** by `bob-cli-ls.land` · 2026-11-15 22:52:21 EST
> **Observed since:** 2026-11-15 22:20:00 EST
>
> Independent reports from bob-cli-ls.7 note #2 and bob-cli-ls.9 note #2, triaged by the bob-cli-ls land agent: under full npm test load, off-clock-link-chips measured 143 ms (ls.7) and 114.4 ms at off-clock-link-chips.cjs:355 (ls.9). Isolated reruns passed (8.4 ms; 79/79). The subscription phases did not touch the off-clock chip code.

> **+1** by `bob-cli-lt.land` · 2026-11-15 23:13:16 EST
> **Observed since:** 2026-11-15 22:45:01 EST
>
> Triaged by bob-cli-lt land agent from bob-cli-lt.3 note #3 (PROPOSED FOLLOW-UP): off-clock-link-chips 200-link timing assertion failed under full bob-plugins npm test load during the Setup header phase (63ff165) and passed in isolation; no bank-setup involvement.

> **+1** by `bob-cli-m0.land` · 2026-11-16 09:32:37 EST
> **Observed since:** 2026-11-16 09:16:27 EST
>
> bob-cli-m0.1 note #1 (PROPOSED FOLLOW-UP, 2026-11-16): off-clock-link-chips perf budget failed only under full bob-plugins npm test load and passed in isolation, reproduced on a pristine HEAD worktree at 1caabb8; relayed by the bob-cli-m0 land agent.

> **+1** by `bob-cli-mc.land` · 2026-11-16 14:48:28 EST
> **Observed since:** 2026-11-16 14:09:05 EST
>
> bob-plugins cf25d60 + bob-cli-mc land edits, full npm test on apollo 2026-11-16 (14 fails): off-clock-link-chips 200-link / 50-target Live Preview build failed its budget (92 ms) under full-suite load.

> **+1** by `bob-cli-mj.land` · 2026-11-16 20:58:20 EST
> **Observed since:** 2026-11-16 20:47:20 EST
>
> Reproduced by bob-cli-mj.land on bob-plugins master b5491d3 (2026-11-16, full npm test: 7118 tests, 14 fail; follow-up proposed by bob-cli-mj.2/.4/.6): test-ledger-tools-off-clock-link-chips.cjs:355 200-link build took 153.0 ms under full parallel load.

> **+1** by `bob-cli-mf.land` · 2026-11-17 04:52:19 EST
> **Observed since:** 2026-11-17 04:27:25 EST
>
> bob-cli-mf.land full bob-plugins npm test on master 9ae8142 (2026-11-17): off-clock-link-chips.cjs:355 200-link build 141.7 ms under full load; also fails on pre-epic base e35afc1~1 export.

> **+1** by `bob-cli-mu.land` · 2026-11-17 17:00:25 EST
> **Observed since:** 2026-11-17 16:52:16 EST
>
> Proposed by bob-cli-mu.1 note #3, bob-cli-mu.2 note #1, and bob-cli-mu.3 note #1; triaged by bob-cli-mu.land. These phase reports independently describe full npm test timing failures with unchanged isolated/clean-tree passes; mu changes only schema navigation/visuals and bank setup. The off-clock-link-chips node matches this existing task. No new full-suite failure is claimed by the lander; affected schema/record/bank suites pass on f80d0dd.

> **+1** by `bob-cli-ms.land` · 2026-11-17 22:14:58 EST
> **Observed since:** 2026-11-17 21:57:01 EST
>
> bob-cli-ms landing triage: off-clock-link-chips failed under full-suite load in ms.4 note #2 (203.5ms) and ms.5 note #2 (120.1ms); passed isolated. Not caused by Record Card fragments.

## References

- file:monitor-retained-log:kchgevk2nxvh
- file:explicit:ee5e5d9745608935c548c92b
- file:explicit:918a90b28fcc622a5bcac02a

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ju: off-clock link chips 200-link Live Preview 35 ms wall-clock assertion flakes under full npm test load [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1cd--code][1] | Check current existing trackers and planned conditional closures | 1 |
| read-by | [agent:1cv--1][2] | Check exact duplicate failures and causal subscription epic scope before recording verification failures | 2 |
| read-by | [agent:bob-cli-kr.4.1.land][3] | Confirm candidate duplicate for off-clock link chips full-suite perf failure | 2 |
| read-by | [agent:bob-cli-ld.3][4] | Need tracker details for the 200-link Live Preview budget flake seen in npm test | 1 |
| read-by | [agent:bob-cli-lj.4--1][5] | Match clean-base off-clock link chips timing failure to existing tracking | 1 |
| read-by | [agent:bob-cli-lm.2][6] | Confirm the existing tracker for the baseline 200-link performance assertion | 1 |
| read-by | [agent:bob-cli-ls.9][7] | Cite off-clock 25ms flake bead in follow-up | 1 |
| read-by | [agent:bob-cli-ls.land--2][8] | cite timing flake bead for bank subscription closeout | 1 |
| read-by | [agent:bob-cli-lt.land][9] | Candidate duplicate for bob-cli-lt follow-up triage | 1 |
| read-by | [agent:bob-cli-mf.land][10] | Check status of matching pre-existing failure task | 1 |
| read-by | [agent:bob-cli-mr.1][11] | checking if timing flake covers off-clock-link-chips | 2 |
| read-by | [agent:bob-cli-ms.4][12] | Need status of off-clock-link-chips flake bead | 1 |
| read-by | [agent:bob-cli-ms.8.1--1][13] | Check whether this existing bead tracks the full-suite performance budget failures before adding a proposed follow-up | 1 |
| read-by | [agent:bob-cli-ms.land][14] | Check perf-flake task status for ms follow-up triage | 2 |
| read-by | [agent:bob-cli-n5.land][15] | Need ju scope for the T4 live-preview CPU gate phase | 1 |
| read-by | [agent:bob-cli-n7.4--1][16] | Need the assigned task scope and recorded diagnostics before closing | 1 |
| read-by | [agent:dc--code][17] | Need the candidate flake report after off-clock 200-link budget failed once under npm test | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1cd.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1cv.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kr.4.1.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ld.3/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-lj.4.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-lm.2/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ls.9/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ls.land.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-lt.land.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mf.land/README.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mr.1/README.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ms.4/README.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ms.8.1.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ms.land/README.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n5.land.md
[16]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n7.4.md
[17]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.dc.md

<!-- sase:referenced-by:end -->
