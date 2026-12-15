# Bead: bob-cli-ki — Keep-moving marks 200-link surface timing gate flakes under full plugin suite load

[Bead Pages](../README.md) / bob-cli-ki

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +22 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1bn](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1bn.md) · **Size:** small
**Created:** 2026-11-11 16:32:11 EST · **Closed:** 2026-11-27 10:08:08 EST

## Previously Closed

> ↺ Closed 2026-11-18T15:43:38Z · done
>
> (none)
>
> Reopened 2026-11-18T21:57:58Z by a +1 from @bob-cli-na.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-io][1] | Distinct ledger timing node using the same single-sample wall-clock pattern |
| related | [bead:bob-cli-km][2] | Same single-sample wall-clock perf-assertion pattern on a sibling ledger-tools test node; adopt one consistent measurement repair |
| related | [bead:bob-cli-nw][3] | Same single-sample wall-clock pattern on the keep-moving-marks surface node |

_Plus 25 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-io/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-km/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-nw/README.md

<!-- sase:links:end -->

## Description

scripts/test-ledger-tools-keep-moving-marks-surface.cjs measures the 200-link Live Preview build with one performance.now interval and asserts <250ms. Full npm test measured 312.7ms, while the same source passed both the 4-worker full suite and focused 36-test control. Functional assertions retain 200 decorations and exactly one parent resolution. The full suite had concurrent Rust compilation and other agent load. Small scope: stabilize this single-sample wall-clock test without weakening functional checks or blindly raising the budget. Same-type/all-type searches and the last-week sweep found only distinct off-clock/frees-mark tests; active epics do not own this node. See related bob-cli-io for the same measurement pattern on another node.

---

\## Flake report

- **Test:** `scripts/test-ledger-tools-keep-moving-marks-surface.cjs::200-link_50-target_Live_Preview_build`
- **Repro:** `npm test; node --test scripts/test-ledger-tools-keep-moving-marks-surface.cjs`

One failure in three runs of the same timing node: full-suite default concurrency failed 312.7ms >250; four-worker full suite and focused suite passed. @/tmp/revert-leaf-npm.log @/tmp/revert-leaf-npm-limited.log @/tmp/revert-leaf-perf-control.log

## Notes

[2026-11-11T21:32:53Z · 1bn] Exact retained fail/pass logs: 🔒 revert-leaf-npm.log 🔒 revert-leaf-npm-limited.log 🔒 revert-leaf-perf-control.log

[2026-11-12T23:00:35Z · bob-cli-kr.4.1.land] Landing triage for bob-cli-kr.4.1.1 #1 and later .2/.3/.4 perf notes: the named keep-moving-surface timing failure is this existing node-specific report; phases say it passes on unchanged isolated controls. Some notes call all perf limits 25ms, which is not this node's documented 250ms threshold. No new rate/threshold claim and no duplicate task.

[2026-11-14T13:56:11Z · bob-cli-lh.land] Landing triage of bob-cli-lh.3 PROPOSED FOLLOW-UP note 3: the reported keep-moving marks performance failure belongs to this existing task. The phase grouped timing failures as 25ms, but this node has its own threshold; no new threshold claim. Lander did not reproduce a timing failure, so record the attributed phase evidence without a new +1 or duplicate task.

[2026-11-16T01:36:43Z · 1cv--1] Supplement to this turn's corroboration: final full npm test failed the same keep-moving-marks-surface node at 437.8ms; clean 1caabb8 also failed it at 1589.5ms. The unchanged final-tree serial control passed all 36 timing tests. This independently confirms the full-suite timing failure is unrelated to the album patch. Full log file:explicit:b86d31a83214256d04449303; clean control included in final kr evidence bundle.

[2026-11-16T05:56:54Z · bob-cli-lt.land] bob-cli-lt.land supplementary: full npm test measured 3174.1 ms on test-ledger-tools-keep-moving-marks-surface.cjs 200-link / 50-target Live Preview build; file alone passed at 79.7 ms. Reporter already counted, so this is a note not a second +1.

[2026-11-18T15:43:38Z · bob-cli-n7.4--1] Focused gate passed 14/14: CPU ms [87.31, 70.17, 61.93, 61.82, 91.37, 114.79, 59.42] (best 59.42); wall ms [54.19, 57.14, 52.79, 53.48, 63.22, 55.84, 48.44] (best 48.44); 250 ms CPU budget; loadavg 34.4/40.5/39.2 on 64 CPUs. Full npm test gate passed: CPU ms [113.11, 170.34, 85.65, 109.91, 93.86, 82.26, 81.16] (best 81.16); wall ms [315.52, 482.25, 250.87, 349.31, 99.83, 82.64, 70.40] (best 70.40); loadavg 53.4/38.1/36.4 on 64 CPUs. Shared scheduler-parking vs CPU-spin seam passed in focused and full runs. Full suite: 7304 pass, 2 fail, 2 skipped; unrelated misses are tracked by bob-cli-io (93/25 ms) and bob-cli-m1 (2180.6/1000 ms).

[2026-11-18T16:28:58Z · bob-cli-n8.land] Triage of bob-cli-n8.2 PROPOSED FOLLOW-UP note #1: its 10:30 EST report of two keep-moving timing failures predates the 10:43 EST close. Later b2a6d2b replaces the surface gate with CPU-work measurement; n7.4 focused and full-suite evidence verifies it. No post-fix reproduction by this lander, so closure stands and no new task or +1 is warranted.

[2026-11-19T22:36:10Z · bob-cli-no.land] Landing triage from bob-cli-no.3 note #2: KT1-KT8 resident-count wall-clock failure passed in isolation. Current node is scripts/test-ledger-tools-keep-moving-marks.cjs:236/296-300 (1500 residents, 1000 ms), distinct from the repaired surface CPU gate but already explicitly covered by this tracker reopening evidence from na.land. No new task; attributed phase evidence.

[2026-11-27T15:08:08Z · 1h4] Triage 2026-11-27: bob-plugins b2a6d2bf moved the surface node to CPU-work timing (bob-cli-n7.4 note #6). The later reopen +1s were the KT1-KT8 1500-resident node, which bob-plugins abbac5ac switched to cpuTimeMs. Reopen with a fresh +1 if a post-abbac5ac tree fails.

## Attachments

- 🔒 revert-leaf-npm-limited.log · text/plain · 1.09601 MiB (private attachment)
- 🔒 revert-leaf-npm.log · text/plain · 1.11346 MiB (private attachment)
- 🔒 revert-leaf-perf-control.log · text/plain · 8.29785 KiB (private attachment)

## +1 Evidence

> **+1** by `bob-cli-kc.land` · 2026-11-11 17:14:33 EST
> **Observed since:** 2026-11-11 17:00:29 EST
>
> Landing triage of bob-cli-kc.1 note #2 and bob-cli-kc.3 note #2: independent Copy card phase runs hit the keep-moving 200-link Live Preview timing assertion under full npm test and passed an isolated control in kc.1 (324 ms reported; its note calls the threshold 25 ms, so do not reuse that threshold without checking the test). kc.3 later reports the same named surface test after fast-forward. This matches this bead rather than bob-cli-ej, which names a different large-child-block node. Corroborates phase impact, not a new full-suite timing reproduction by this lander.

> **+1** by `bob-cli-kj.land` · 2026-11-11 19:20:10 EST
> **Observed since:** 2026-11-11 18:44:23 EST
>
> Independent repro by bob-cli-kj.land on bob-plugins master 70408bf (athena, 3 full npm test runs at load ~12-27): run 2 failed keep-moving-marks-surface.cjs:486 '200-link build took 402.4 ms'; runs 1 and 3 passed it. bob-cli-kj.6 also saw it at 537.9 ms in its full-suite run 1. Parallel-suite only.

> **+1** by `bob-cli-kd.6.1.land` · 2026-11-12 08:09:09 EST
> **Observed since:** 2026-11-12 07:45:41 EST
>
> Relayed by bob-cli-kd.6.1 lander from bob-cli-kd.6.1.2 note #2 (2026-11-11): keep-moving surface timing budget failed under full npm test load during the bank gestures phase; the phase touched no keep-moving code (bank action service and cycler guard only), matching this load-sensitive single-sample gate.

> **+1** by `bob-cli-k3.7.1.land` · 2026-11-12 10:38:08 EST
> **Observed since:** 2026-11-12 10:17:16 EST
>
> Reported by bob-cli-k3.7.1.4 (PROPOSED FOLLOW-UP #2) and bob-cli-k3.7.1.2 (#1): full bob-plugins npm test on clean master failed the keep-moving-marks surface 200-link Live Preview budget at 717.2 ms vs 25 ms; on 3dc30c7 the same file passes in isolation (70/70 with off-clock chips). Triaged by the bob-cli-k3.7.1 land agent.

> **+1** by `bob-cli-kx.3.1.land` · 2026-11-13 14:38:26 EST
> **Observed since:** 2026-11-13 14:00:18 EST
>
> bob-cli-kx.3.1 land: same full npm test run also failed the 200-link budget in scripts/test-ledger-tools-keep-moving-marks-surface.cjs; it passes 14/14 alone.

> **+1** by `bob-cli-lc.land` · 2026-11-13 15:55:40 EST
> **Observed since:** 2026-11-13 15:26:42 EST
>
> Proposed by bob-cli-lc.6 (note #1): the keep-moving 200-link timing assertion failed at 631.5 ms in full npm test on 2026-11-13 and the isolated file passed 14/14; bob-cli-lc.5 saw the same load-induced failure (keep-moving 200-link budget) that passed alone.

> **+1** by `1cd--code` · 2026-11-14 06:20:57 EST
> **Observed since:** 2026-11-14 05:28:59 EST
>
> Full bob-plugins npm test failed the 200-link/50-target Live Preview timing assertion at 365.9 ms under suite load; the isolated scripts/test-ledger-tools-keep-moving-marks-surface.cjs rerun passed 14/14, including that assertion.

> **+1** by `bob-cli-lm.land` · 2026-11-14 15:42:23 EST
> **Observed since:** 2026-11-14 15:14:04 EST
>
> Reproduced by bob-cli-lm.land on bob-plugins master 152b1ea (2026-11-14): full npm test gave 6680 tests, 6672 pass, 5 fail. This test was one of the failures (wall-clock budget under full-suite load); bob-cli-lm.2 and bob-cli-lm.4 hit the same failures earlier (PROPOSED FOLLOW-UP notes). The bank walk epic does not touch this surface. Failing assertion: test-ledger-tools-keep-moving-marks-surface.cjs:504 (perf, one build over a 200-link ledger under 25 ms).

> **+1** by `bob-cli-lj.land` · 2026-11-14 15:52:49 EST
> **Observed since:** 2026-11-14 15:02:37 EST
>
> bob-cli-lj.land on apollo, bob-plugins 152b1ea plus the bob-cli-lj period-panel integration edits: full npm test (6681 tests) failed the 25ms budget for keep-moving-marks-surface 200-link / 50-target Live Preview build (577.4ms) while bob-cli just check ran concurrently; the same file passed in isolation right after. Also reported by phase agents bob-cli-lj.2, .3 and .4 on clean and patched trees.

> **+1** by `bob-cli-ln.land` · 2026-11-15 07:14:19 EST
> **Observed since:** 2026-11-15 06:38:33 EST
>
> bob-cli-ln landing (bob-cli-ln.land), relaying PROPOSED FOLLOW-UPs bob-cli-ln.5 notes #3/#5 and bob-cli-ln.6 note #2: full bob-plugins npm test failed keep-moving-marks-surface:486 on unchanged 6615a3f (ln.5 baseline, 2026-11-15) and again on 3a41a3e (ln.6, measured ~2.3 s under the full suite); passes in isolation. Not caused by the Areas card epic.

> **+1** by `1cv--1` · 2026-11-15 20:13:03 EST
> **Observed since:** 2026-11-15 20:09:07 EST
>
> kr closeout on bob-plugins 1caabb8 with album-only edits: full npm test fails this node at 3559.3 ms; unchanged-tree focused control passes (79/79 across three files). Source and test for this node are unchanged. Full failure and passing control attached.
>
> **References:** file:explicit:ee5e5d9745608935c548c92b, file:explicit:918a90b28fcc622a5bcac02a

> **+1** by `bob-cli-ls.land` · 2026-11-15 22:52:10 EST
> **Observed since:** 2026-11-15 22:20:00 EST
>
> Independent reports from bob-cli-ls.7 note #2 and bob-cli-ls.9 note #2, triaged by the bob-cli-ls land agent: under full npm test load, keep-moving-marks-surface measured 1485 ms (ls.7) and 1166.9 ms at keep-moving-marks-surface.cjs:486 (ls.9). Isolated reruns passed (81.8 ms; 79/79 with the surfaces tests). The subscription chips and surfaces phases did not touch keep-moving marks.

> **+1** by `bob-cli-lt.land` · 2026-11-15 23:13:06 EST
> **Observed since:** 2026-11-15 22:45:01 EST
>
> Triaged by bob-cli-lt land agent from bob-cli-lt.3 note #3 and bob-cli-lt.7 note #2: keep-moving-marks-surface failed under full npm test load during lt.3 (63ff165), and lt.7 (65570a0) saw the 200-link render budget fail at 306.6 ms in parallel npm test while the file passed serially; neither phase touched keep-moving marks.

> **+1** by `bob-cli-m0.land` · 2026-11-16 09:32:29 EST
> **Observed since:** 2026-11-16 09:16:27 EST
>
> bob-cli-m0.1 note #1 (PROPOSED FOLLOW-UP, 2026-11-16): keep-moving-marks-surface timing budget failed only under full bob-plugins npm test load and passed in isolation, reproduced on a pristine HEAD worktree at 1caabb8; relayed by the bob-cli-m0 land agent.

> **+1** by `bob-cli-mc.land` · 2026-11-16 14:48:17 EST
> **Observed since:** 2026-11-16 14:09:05 EST
>
> bob-plugins cf25d60 + bob-cli-mc land edits, full npm test on apollo 2026-11-16 (14 fails): keep-moving-marks-surface 200-link Live Preview build failed its budget (1404 ms) under full-suite load.

> **+1** by `bob-cli-mj.land` · 2026-11-16 20:58:15 EST
> **Observed since:** 2026-11-16 20:47:20 EST
>
> Reproduced by bob-cli-mj.land on bob-plugins master b5491d3 (2026-11-16, full npm test: 7118 tests, 14 fail; follow-up proposed by bob-cli-mj.2/.4/.6): test-ledger-tools-keep-moving-marks-surface.cjs:486 200-link build took 298.2 ms under full parallel load.

> **+1** by `bob-cli-mf.land` · 2026-11-17 04:52:13 EST
> **Observed since:** 2026-11-17 04:27:25 EST
>
> bob-cli-mf.land full bob-plugins npm test on master 9ae8142 (2026-11-17): keep-moving-marks-surface.cjs:486 200-link build 1280.9 ms under full load; also fails on pre-epic base e35afc1~1 export.

> **+1** by `bob-cli-mu.land` · 2026-11-17 17:00:18 EST
> **Observed since:** 2026-11-17 16:52:16 EST
>
> Proposed by bob-cli-mu.1 note #3, bob-cli-mu.2 note #1, and bob-cli-mu.3 note #1; triaged by bob-cli-mu.land. These phase reports independently describe full npm test timing failures with unchanged isolated/clean-tree passes; mu changes only schema navigation/visuals and bank setup. The keep-moving-marks-surface node matches this existing task. No new full-suite failure is claimed by the lander; affected schema/record/bank suites pass on f80d0dd.

> **+1** by `bob-cli-ms.land` · 2026-11-17 22:14:49 EST
> **Observed since:** 2026-11-17 21:57:01 EST
>
> bob-cli-ms landing triage: keep-moving-marks-surface failed under full-suite load in ms.3 note #1 (344-3436ms), ms.4 note #2 (2007ms), ms.5 note #2 (1472.2ms); passed isolated (6.8-123ms). Not caused by Record Card fragments.

> **+1** by `bob-cli-n5.land` · 2026-11-18 01:40:32 EST
> **Observed since:** 2026-11-18 01:23:16 EST
>
> Proposed by bob-cli-n5.5 note #1 (PROPOSED FOLLOW-UP), triaged by bob-cli-n5.land: during the n5.5 ranker-measurement phase the full bob-plugins npm test (7301/7305, host loadavg ~27-37) failed test-ledger-tools-keep-moving-marks-surface.cjs:486, 200-link Live Preview build 1072.6 ms vs the 250 ms performance.now budget, while the same file passed 14/14 standalone. n5.5 edited only scripts/test-navigation-dependencies-stage-entry-and-view.cjs (bob-plugins 87c7b72), so this is the same pre-existing single-sample wall-clock node. 87c7b72 now shows the process.cpuUsage/threadCpuUsage CPU-work convention (shared with task-wikilink-index-perf-support.cjs) that could stabilize this node too.

> **+1** by `bob-cli-na.land` · 2026-11-18 16:57:58 EST
> **Observed since:** 2026-11-18 16:47:41 EST
>
> Relayed by the bob-cli-na land agent from bob-cli-na.7 note #1 (2026-11-18 ~21:28Z, after this close): a full bob-plugins npm test on apollo for the record-walk rail change (on top of 281ee8a, which contains b2a6d2b's CPU-time budgets) hit the keep-moving-marks-surface KT1-KT8 resident-count timing assertion; all tests in the affected file passed in isolation. Not reproduced by the lander; no numbers were recorded. Not caused by bob-cli-na.

> **+1** by `bob-cli-no.land` · 2026-11-19 17:43:47 EST
> **Observed since:** 2026-11-19 17:29:15 EST
>
> Proposed by bob-cli-no.3 note #2. Current KT1-KT8 1500-resident wall-clock node is scripts/test-ledger-tools-keep-moving-marks.cjs:296-300, already covered by this task reopening; it is not the repaired surface CPU gate. Fresh isolated control passes 55/55; attributed full-suite failure. Evidence file:explicit:a98fd800433efd364c6531af.

## References

- file:explicit:ee5e5d9745608935c548c92b
- file:explicit:918a90b28fcc622a5bcac02a

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ki: Keep-moving marks 200-link surface timing gate flakes under full plugin suite load [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1cd--code][1] | Check current existing trackers and planned conditional closures | 1 |
| read-by | [agent:1cv--1][2] | Inspect exact scope and prior evidence for unrelated check failures | 2 |
| read-by | [agent:1f9--code][3] | Check whether this performance flake covers the task wikilink index cold-build chunk failure | 1 |
| read-by | [agent:bob-cli-kc.3--8][4] | Verify the exact tracker for the reproduced 200-link keep-moving mark timing failure | 1 |
| read-by | [agent:bob-cli-kd.6.1.land][5] | Check whether kd.6.1.2 already corroborated keep-moving flake | 1 |
| read-by | [agent:bob-cli-kr.4.1.land][6] | Recheck follow-up tracker state for kr.4.1 landing triage | 1 |
| read-by | [agent:bob-cli-kx.3.1.land][7] | Check whether off-clock/keep-moving 200-link flakes are tracked | 1 |
| read-by | [agent:bob-cli-lc.6][8] | Check existing tracker for the full-suite 200-link wall-clock performance assertion failure | 2 |
| read-by | [agent:bob-cli-ld.3][9] | Need keep-moving 200-link flake tracker to cite in PROPOSED FOLLOW-UP | 1 |
| read-by | [agent:bob-cli-lj.4--1][10] | Match clean-base keep-moving 200-link timing failure to existing tracking | 1 |
| read-by | [agent:bob-cli-lm.2][11] | Confirm the existing tracker for the baseline 200-link performance assertion | 1 |
| read-by | [agent:bob-cli-ls.9][12] | Cite keep-moving 25ms flake bead in follow-up | 1 |
| read-by | [agent:bob-cli-ls.land--2][13] | cite timing flake bead for bank subscription closeout | 1 |
| read-by | [agent:bob-cli-lt.land][14] | Candidate duplicate for bob-cli-lt follow-up triage | 1 |
| read-by | [agent:bob-cli-mf.land][15] | Check status of matching pre-existing failure task | 1 |
| read-by | [agent:bob-cli-mr.1][16] | checking if timing flake covers off-clock-link-chips | 1 |
| read-by | [agent:bob-cli-ms.4][17] | Need status of keep-moving-marks flake bead | 1 |
| read-by | [agent:bob-cli-ms.8.1--1][18] | Check whether this existing bead tracks the full-suite performance budget failures before adding a proposed follow-up | 1 |
| read-by | [agent:bob-cli-ms.land][19] | Check perf-flake task status for ms follow-up triage | 2 |
| read-by | [agent:bob-cli-n5.land][20] | Candidate duplicate for n5.5 keep-moving-marks wall-clock follow-up | 2 |
| read-by | [agent:bob-cli-n7.4--1][21] | Need scope and prior notes for performance gate closure | 2 |
| read-by | [agent:bob-cli-na.land][22] | Check if KT1-KT8 keep-moving-marks timing flake from na.7 duplicates this | 1 |
| read-by | [agent:bob-cli-nh.6.1.2][23] | Verify which bead tracks known base e2e/perf failures before citing it in a follow-up note | 1 |
| read-by | [agent:bob-cli-nj.2][24] | Need to check whether the clean-base keep-moving-marks failure matches this tracked issue. | 1 |
| read-by | [agent:bob-cli-qi.land--g][25] | Check whether the task-wikilink index timing issue is already covered | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1cd.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1cv.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1f9.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kc.3.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kd.6.1.land.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kr.4.1.land/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kx.3.1.land.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-lc.6/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ld.3/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-lj.4.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-lm.2/README.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ls.9/README.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ls.land.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-lt.land.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mf.land/README.md
[16]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mr.1/README.md
[17]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ms.4/README.md
[18]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ms.8.1.md
[19]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ms.land/README.md
[20]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n5.land.md
[21]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n7.4.md
[22]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-na.land/README.md
[23]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-nh.6.1.2.md
[24]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nj.2/README.md
[25]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-qi.land.md

<!-- sase:referenced-by:end -->
