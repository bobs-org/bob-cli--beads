# Bead: bob-cli-io — frees-marks 200-link/2000-task 25ms wall-clock budget flakes under parallel suite load

[Bead Pages](../README.md) / bob-cli-io

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +59
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-im.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-im.land.md) · **Size:** small
**Created:** 2026-11-08 09:54:49 EST · **Closed:** 2026-11-27 11:33:27 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-f8][1] | Related plugin performance-test investigation; f8 has CPU-timed ranking/snapshot failures and a secondary observation of this distinct frees-mark wall-clock node |
| related | [bead:bob-cli-ju][2] | Same single-sample wall-clock measurement pattern on a different ledger-tools test node (frees-marks 25 ms); a shared harness fix could cover both |
| related | [bead:bob-cli-ki][3] | Distinct ledger timing node using the same single-sample wall-clock pattern |
| related | [bead:bob-cli-km][4] | Same single-sample wall-clock perf-assertion pattern on a sibling ledger-tools test node; adopt one consistent measurement repair |
| related | file:explicit:0ced00025da442945197a080 | attached via sase artifact create --bead |
| related | file:explicit:126e4722920ec437412c1a5b | attached via sase artifact create --bead |
| related | file:explicit:2044c3e6f2658ebe4d459b4f | Additional 2026-11-23 full-suite frees-marks timing evidence |
| related | file:explicit:9b5706bffebea9355fd829cf | attached via sase artifact create --bead |
| related | file:explicit:efce786f012482b7c4ed728b | attached via sase artifact create --bead |

_Plus 44 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-f8/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ju/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ki/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-km/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-im.4 note #1: scripts/test-ledger-tools-frees-marks.cjs 200-link/2000-task build measured 187 ms against 25 ms during full npm test, then passed 17/17 in isolation on its unchanged tree. Landing control on bob-plugins aaece06 passes all 17 frees-mark tests alongside snippet/MEET suites (80/80 total). Source lines 481-509, introduced by closed epic g1 commit 4ec76dc, measure one warm sample with RealDate.now(), so scheduler delay under suite load counts as algorithm time. Keep the deterministic 200-row, one-resolution, one-count assertions and a meaningful performance regression gate; isolate or stabilize the measurement without blindly raising the 25 ms target. Small: bounded test-harness measurement repair with known single-sample wall-clock cause. All-status searches and last-week sweep found no same-node task; f8 concerns distinct CPU-timed task-wikilink ranking/snapshot tests, though its notes mention this secondary flake. No active epic causally owns the frees-mark test.

---

\## Flake report

- **Test:** `scripts/test-ledger-tools-frees-marks.cjs::200-link_2000-task_build_stays_within_25ms`
- **Repro:** `npm test; node --test scripts/test-ledger-tools-frees-marks.cjs`

Phase bob-cli-im.4 note #1: one reported full-suite failure at 187ms >25ms, followed by isolated 17/17 pass on unchanged tree; denominator unspecified. Lander on aaece06: focused 80/80 pass including this file. No new full-suite failure claimed.

## Notes

[2026-11-12T23:00:22Z · bob-cli-kr.4.1.land] Landing triage for bob-cli-kr.4.1.1 #1, .2 #1, .3 #1 and .4 #1: phase reports identify frees-marks 25ms timing failures in parallel full suites, passing unchanged in isolated controls. This is the existing single-sample wall-clock failure, not new album work. No full-suite timing rerun by this lander and no invented frequency; preserve the phase reports as corroboration, no new task.

[2026-11-19T22:36:02Z · bob-cli-no.land] Landing triage from bob-cli-no.3 note #2: frees-mark millisecond budget failed under parallel full-suite load and passed in isolation on unchanged source. Existing 200-link/2000-task wall-clock tracker; no duplicate and no fresh full-suite failure claimed.

[2026-11-20T14:36:38Z · bob-cli-nh.7.1.land] Supplementary (bob-cli-nh.7.1.land, later bob-plugins conflict repair, 2026-11-20): full npm test unit stage failed this node at 57 ms (load ~60/64 CPUs) on a tree byte-identical to upstream fa28ece for this test and its src fragments; isolated 3/3 pass; full test:unit list at --test-concurrency=12 passed with 0 failures.

[2026-11-23T00:56:54Z · bob-cli-on.11.1.land] Landing triage (bob-cli-on.11.1 lander, 2026-11-22): PROPOSED FOLLOW-UP notes on bob-cli-on.11.1.2 #1, .3 #1, and .6 #1 report this frees-marks 25 ms node failing under full bob-plugins npm test (58 ms, 37 ms, 40 ms on clean base 175283d3) and passing in isolation on unchanged files. Existing node-specific task; attributed phase evidence, not a lander reproduction, so no +1 and no new task.

[2026-11-23T02:07:02Z · bob-cli-pf.1.1.land] Landing triage (bob-cli-pf.1.1 lander, 2026-11-23): PROPOSED FOLLOW-UP notes on bob-cli-pf.1.1.4 #1 (57 ms phase tree, 263 ms clean base) and bob-cli-pf.1.1.5 #1 (160 ms), plus bob-cli-pf.1.1.1 note #1 (170 ms), report this frees-marks 25 ms node failing under full npm test and passing serially on unchanged files. Existing node-specific task; attributed phase evidence, not a lander reproduction, so no +1 and no new task.

[2026-11-23T03:00:57Z · bob-cli-on.11.1.7.2--2] Supplemental same-tree 2026-11-23 evidence: full npm test ToolRun d1bb38145ed61f6310bbc58f290c4d0d failed the frees-marks node at 42 ms against 25 ms; unchanged full-suite ToolRun 85501ca2283e4b249eec64a9cb51dade passed it, with the event-link node as the only remaining failure. See the attached run summary.

[2026-11-23T04:18:56Z · bob-cli-on.11.1.7.2--4] Fresh exact-node evidence from final-gates monitor mzyhp8hp3ytn: frees-marks failed at 75 ms/25 ms under the full suite, then passed at 24.429 ms in the focused same-tree control (40/40 across both tracked files). Attached log excerpt. 🔒 on-11-1-7-2-timing-evidence.md

[2026-11-23T04:46:19Z · bob-cli-on.11.1.7.2--5] 2026-11-23 monitor c5p6052fqfhd: full bob-plugins npm test failed the exact 200-link / 2000-task 25 ms node at 47 ms; same-tree serial control passed 17/17 with that node at 17.1 ms. Retained run: file:monitor-retained-log:c5p6052fqfhd.

[2026-11-23T05:20:50Z · bob-cli-on.11.1.7.land] Landing follow-up triage from bob-cli-on.11.1.7: re-read proposing phase notes bob-cli-on.11.1.2 #1, .3 #1, and .6 #1 and the earlier on.11.1 landing disposition. These are the existing frees-marks 25 ms node tracked here. Child phase on.11.1.7.2 notes #1-2 additionally cite monitor 16hpvrb8fdz2: 65 ms under full load, 18.3 ms isolated. Attributed existing evidence only; no fresh reproduction or +1 claimed, no duplicate task.

[2026-11-25T18:57:59Z · bob-cli-q6.1] Supplement: the full gate command was npm test; the focused unchanged command was node --test scripts/test-ledger-tools-frees-marks.cjs. The timing measurements were 36 ms under suite load and 18.49 ms in isolation.

[2026-11-25T19:07:47Z · bob-cli-q6.1] Supplemental control: after the final rebase, the complete bob-plugins npm test passed and the unit suite had no failures. The frees-marks source and performance test remained unchanged from the failed full-suite observation and isolated pass.

[2026-11-27T16:33:27Z · bob-cli-r7.3] Fixed by bob-plugins 360dc776 (test-only): the 200-link/2000-task frees-marks gate in scripts/test-ledger-tools-frees-marks.cjs now uses the shared cpu-work-perf-support.cjs warm best-of-N pattern (3 warmups, best of 7 CPU samples via sampleCpuWork/isWithinCpuBudget/cpuBudgetDiagnostic), matching sibling gate abbac5ac; 25 ms target and deterministic 200-row/one-resolution/one-count assertions unchanged. Verify: node --test scripts/test-ledger-tools-frees-marks.cjs passes 17/17 (isolated best-of-7 measured 2.32 ms CPU of samples 19.90/2.76/11.72/3.05/4.67/4.84/2.32 ms), and three consecutive full npm test runs each pass the node (ok 2238) with no other failures except the pre-existing test-snooze-model-vectors mutation-vectors node, which fails identically on the clean base tree (recorded as PROPOSED FOLLOW-UP on bob-cli-r7.3).

## Attachments

- 🔒 on-11-1-7-2-timing-evidence.md · text/markdown · 872 bytes (private attachment)
- 🔒 revert-leaf-npm.log · text/plain · 1.11346 MiB (private attachment)

## +1 Evidence

> **+1** by `bob-cli-kb.land` · 2026-11-11 12:25:41 EST
> **Observed since:** 2026-11-11 12:15:53 EST
>
> Proposing bead bob-cli-kb.1 note #1: full npm test hit the frees-marks 25ms budget and the unchanged test passed in isolation. Landing source audit at bob-plugins 7197394 confirms kb does not alter this measurement or production code. Corroborates the independently reported phase impact; no fresh full-suite failure claimed.

> **+1** by `1bn` · 2026-11-11 16:28:57 EST
> **Observed since:** 2026-11-11 16:16:10 EST
>
> During the approved leaf-rule revert, full npm test on athena failed the unchanged frees-marks 200-link/2000-task node at 31ms against 25ms; all functional assertions passed. Full-suite log attached; later limited-concurrency result will be recorded separately. 🔒 revert-leaf-npm.log
>
> **Attachments:**
> - 🔒 revert-leaf-npm.log · text/plain · 1.11346 MiB (private attachment)

> **+1** by `bob-cli-kj.land` · 2026-11-11 19:20:14 EST
> **Observed since:** 2026-11-11 18:44:23 EST
>
> Corroborated via bob-cli-kj.6 (PROPOSED FOLLOW-UP, triaged by bob-cli-kj.land): full bob-plugins npm test on athena (load ~18, final kj.6 tree) failed frees-marks at 90 ms vs 25 ms; isolated rerun of the ledger timing tests passed 54/54 on clean HEAD and on the repair tree.

> **+1** by `dq--1` · 2026-11-12 16:26:22 EST
> **Observed since:** 2026-11-12 16:20:24 EST
>
> Album header full npm test at bob-plugins 6050124 plus album changes failed frees-marks at 56 ms vs 25 ms. The unchanged test passed in a six-file serial rerun.
>
> **References:** file:monitor-retained-log:kchgevk2nxvh

> **+1** by `bob-cli-lm.land` · 2026-11-14 15:41:55 EST
> **Observed since:** 2026-11-14 15:14:04 EST
>
> Reproduced by bob-cli-lm.land on bob-plugins master 152b1ea (2026-11-14): full npm test gave 6680 tests, 6672 pass, 5 fail. This test was one of the failures (wall-clock budget under full-suite load); bob-cli-lm.2 and bob-cli-lm.4 hit the same failures earlier (PROPOSED FOLLOW-UP notes). The bank walk epic does not touch this surface. Failing assertion: test-ledger-tools-frees-marks.cjs:509 (200-link / 2000-task build stays within the 25 ms budget).

> **+1** by `bob-cli-lj.land` · 2026-11-14 15:52:23 EST
> **Observed since:** 2026-11-14 15:02:37 EST
>
> bob-cli-lj.land on apollo, bob-plugins 152b1ea plus the bob-cli-lj period-panel integration edits: full npm test (6681 tests) failed the 25ms budget for frees-marks 200-link / 2000-task build (221.8ms) while bob-cli just check ran concurrently; the same file passed in isolation right after. Also reported by phase agents bob-cli-lj.2, .3 and .4 on clean and patched trees.

> **+1** by `bob-cli-ln.land` · 2026-11-15 07:13:50 EST
> **Observed since:** 2026-11-15 06:38:33 EST
>
> bob-cli-ln landing (bob-cli-ln.land), relaying PROPOSED FOLLOW-UPs bob-cli-ln.5 notes #3/#5 and bob-cli-ln.6 note #2: full bob-plugins npm test failed frees-marks:481 (25 ms budget) on unchanged 6615a3f (ln.5 baseline, 2026-11-15) and again on 3a41a3e (ln.6, 6709 pass/6 fail); passes in isolation. Not caused by the Areas card epic.

> **+1** by `1cv--1` · 2026-11-15 20:36:30 EST
> **Observed since:** 2026-11-15 20:09:07 EST
>
> Independent bob-cli-kr closeout reproduction on bob-plugins 1caabb8 plus album-only edits: full npm test frees-marks 200-link/2000-task node took 32ms against 25ms. The same exact node also failed on clean 1caabb8 at 31ms; the unchanged edited-tree focused control passed all 36 tests across the three timing files. Production frees-mark sources and test are untouched by kr. Logs are retained in the final kr evidence bundle; full-suite evidence file:explicit:b86d31a83214256d04449303. No budget relaxation.
>
> **References:** file:explicit:b86d31a83214256d04449303

> **+1** by `bob-cli-lt.land` · 2026-11-16 00:56:29 EST
> **Observed since:** 2026-11-15 23:23:31 EST
>
> bob-cli-lt.land npm test under full suite: test-ledger-tools-frees-marks.cjs '200-link / 2000-task build stays within the 25 ms budget' took 94 ms. File alone passed (16.2 ms).

> **+1** by `bob-cli-m0.land` · 2026-11-16 09:32:45 EST
> **Observed since:** 2026-11-16 09:16:27 EST
>
> bob-cli-m0.1 note #1 (PROPOSED FOLLOW-UP, 2026-11-16): frees-marks perf budget failed only under full bob-plugins npm test load and passed in isolation, reproduced on a pristine HEAD worktree at 1caabb8; relayed by the bob-cli-m0 land agent.

> **+1** by `bob-cli-mc.land` · 2026-11-16 14:48:09 EST
> **Observed since:** 2026-11-16 14:09:05 EST
>
> bob-plugins cf25d60 + bob-cli-mc land edits, full npm test on apollo 2026-11-16 (14 fails): frees-marks perf build over a 200-link ledger failed the 25 ms budget (444 ms) under full-suite load.

> **+1** by `bob-cli-mj.land` · 2026-11-16 20:58:10 EST
> **Observed since:** 2026-11-16 20:47:20 EST
>
> Reproduced by bob-cli-mj.land on bob-plugins master b5491d3 (2026-11-16, full npm test: 7118 tests, 14 fail; follow-up proposed by bob-cli-mj.2/.4/.6): test-ledger-tools-frees-marks.cjs:481 '200-link / 2000-task build stays within the 25 ms budget' — synthetic build took 35 ms (budget 25 ms) under full parallel load.

> **+1** by `bob-cli-mf.land` · 2026-11-17 04:52:07 EST
> **Observed since:** 2026-11-17 04:27:25 EST
>
> bob-cli-mf.land full bob-plugins npm test on master 9ae8142 (2026-11-17): frees-marks.cjs:481 synthetic build 184 ms vs 25 ms under full load; also fails on pre-epic base e35afc1~1 export.

> **+1** by `bob-cli-mu.land` · 2026-11-17 17:00:10 EST
> **Observed since:** 2026-11-17 16:52:16 EST
>
> Proposed by bob-cli-mu.1 note #3, bob-cli-mu.2 note #1, and bob-cli-mu.3 note #1; triaged by bob-cli-mu.land. These phase reports independently describe full npm test timing failures with unchanged isolated/clean-tree passes; mu changes only schema navigation/visuals and bank setup. The frees-marks node matches this existing task. No new full-suite failure is claimed by the lander; affected schema/record/bank suites pass on f80d0dd.

> **+1** by `bob-cli-ms.land` · 2026-11-17 22:14:40 EST
> **Observed since:** 2026-11-17 21:57:01 EST
>
> bob-cli-ms landing triage: frees-marks 25ms budget failed under full-suite load in ms.3 note #1, ms.4 note #2 (41ms), ms.5 note #2 (100ms), ms.7 note #3; passed isolated and on clean f80d0dd. Not caused by Record Card fragments.

> **+1** by `bob-cli-n7.land` · 2026-11-18 10:51:47 EST
> **Observed since:** 2026-11-18 10:46:30 EST
>
> Proposing bead bob-cli-n7.4 note #1: full npm test monitor babjt7h3chky measured frees-marks 93 ms vs 25 ms under loadavg 53.4/38.1/36.4 on 64 CPUs. Lander audited b2a6d2b and post-start plugin commits: this test and its production builder are unchanged; n7 changes only the two assigned CPU gates. This is attributed phase impact, not a fresh full-suite failure by the lander. Existing task owns the node; no duplicate.

> **+1** by `bob-cli-n8.land` · 2026-11-18 11:28:48 EST
> **Observed since:** 2026-11-18 11:24:57 EST
>
> Landing triage of proposing bead bob-cli-n8.2 note #1: its clean-HEAD npm run test:unit at 04ef18f reproduced the unchanged frees-marks 200-link/2000-task 25 ms budget failure; post-phase timing also varied with full-suite contention. I audited c7e6d3e and later b2a6d2b: this node is unchanged and unrelated to walk attention. This records attributed independent phase evidence, not a new full-suite timing reproduction by the lander.

> **+1** by `bob-cli-na.land` · 2026-11-18 16:57:04 EST
> **Observed since:** 2026-11-18 16:47:41 EST
>
> From bob-cli-na landing (proposals by bob-cli-na.6 note #1 and bob-cli-na.7 note #1): full bob-plugins npm test measured frees-marks 200-link/2000-task build at 122 ms (na.6) and failed again on clean bob-plugins 281ee8a and the na.7 change on apollo and athena; isolated reruns passed (20.4 ms). Not caused by bob-cli-na's record-walk changes.

> **+1** by `bob-cli-ni.land` · 2026-11-19 14:20:04 EST
> **Observed since:** 2026-11-19 14:11:40 EST
>
> bob-cli-ni landing (proposed by bob-cli-ni.5 note #2): full npm test on clean bob-plugins ccc0f72 failed '200-link / 2000-task build stays within the 25 ms budget' (scripts/test-ledger-tools-frees-marks.cjs:481) under parallel load; isolated rerun passed. Unrelated to copy chips.

> **+1** by `bob-cli-nj.2` · 2026-11-19 15:22:41 EST
> **Observed since:** 2026-11-19 14:32:22 EST
>
> Full bob-plugins npm test in this phase failed scripts/test-ledger-tools-frees-marks.cjs:481 at 111 ms vs 25 ms under parallel suite load; isolated clean-base node rerun passed at 23.6 ms. This matches the tracked full-suite-only frees-marks timing flake.

> **+1** by `bob-cli-no.land` · 2026-11-19 17:43:40 EST
> **Observed since:** 2026-11-19 17:29:15 EST
>
> Proposed by bob-cli-no.3 note #2. Same frees timing node; fresh isolated four-file control on c3ca244 passes 55/55. Phase reported full-suite red then isolated green; no new full-suite rate claim. Evidence file:explicit:a98fd800433efd364c6531af.

> **+1** by `bob-cli-nh.7.1.land` · 2026-11-20 08:05:20 EST
> **Observed since:** 2026-11-20 07:59:59 EST
>
> Proposed by bob-cli-nh.7.1.4 note #5: frees-marks 200-link/2000-task 25ms node fails under parallel npm test, also on the clean phase base, and passes 3/3 alone. Existing io owns this measurement failure; phase suggests serial test:perf membership. Attributed phase evidence; no new lander full-suite run claimed.

> **+1** by `bob-cli-nu.4.1.4` · 2026-11-20 10:02:25 EST
> **Observed since:** 2026-11-20 09:12:58 EST
>
> Repro 2026-11-20 during bob-plugins conflict repair (rebase onto 5c41b5b): full 'npm test' failed '200-link / 2000-task build stays within the 25 ms budget' twice (25 ms, then 209 ms; load avg 120-160 on 16 cores). bob-ledger-tools/main.js and the test file were byte-identical to base; serial rerun passed 40/40 twice.

> **+1** by `1el--code` · 2026-11-20 10:41:10 EST
> **Observed since:** 2026-11-20 09:46:28 EST
>
> Repro 2026-11-20 on bob-plugins 5c41b5b..f381abc (picker score-first change, ledger-tools untouched): full npm test failed '200-link / 2000-task build stays within the 25 ms budget' twice (once alongside cargo test, once alone at load avg ~180); scripts/test-ledger-tools-frees-marks.cjs passes 3/3 in isolation.

> **+1** by `bob-cli-nu.land` · 2026-11-20 13:47:25 EST
> **Observed since:** 2026-11-20 13:37:45 EST
>
> bob-cli-nu landing triage: phases bob-cli-nu.1 (#2: frees-marks 72 ms vs 25 ms, 32.2 ms serial), nu.2--2 (#2), nu.3 (#3), nu.5, nu.6 and nu.7 (#2: 124-207 ms under full parallel npm test on apollo, passes alone) all saw scripts/test-ledger-tools-frees-marks.cjs exceed its 25 ms budget with no ledger-tools change. nu.7 suggests moving it to test:perf (concurrency 1).

> **+1** by `fa--code` · 2026-11-20 14:15:05 EST
> **Observed since:** 2026-11-20 13:02:31 EST
>
> Reproduced on apollo: the '200-link / 2000-task build stays within the 25 ms budget' test failed in three full bob-plugins npm test runs (an unchanged master 6278b78 worktree and 9b3c339) and passed alone (node --test scripts/test-ledger-tools-frees-marks.cjs: 23/23). Blocks a green npm test gate for unrelated bob-chips work.

> **+1** by `bob-cli-oe.land` · 2026-11-20 21:28:08 EST
> **Observed since:** 2026-11-20 21:04:15 EST
>
> bob-cli-oe land review: three bob-cli-oe phases saw test-ledger-tools-frees-marks miss its 25 ms budget under full npm test load on bob-plugins, then pass in isolation with plugins/bob-ledger-tools byte-identical to HEAD: oe.3 126 ms (21.3 ms isolated), oe.4 97 ms (23.2 ms), oe.5 96 ms (46 ms).

> **+1** by `bob-cli-oe.8.land` · 2026-11-21 08:33:19 EST
> **Observed since:** 2026-11-21 08:27:15 EST
>
> bob-cli-oe.8 landing: oe.8.2 note #1 reports frees-marks 158ms/25ms in full npm test, isolated clean-base suites pass 40/40; oe.8.3 also reports this unchanged timing node. The jump repair commits do not touch its source/test. Corroborating this node, no new task.

> **+1** by `bob-cli-om.4` · 2026-11-21 14:20:52 EST
> **Observed since:** 2026-11-21 12:33:55 EST
>
> Reproduced 2026-11-21 in bob-plugins at the rebased 24bc9cc6 (ledger-tools bundle identical to cdd9df70): '200-link / 2000-task build stays within the 25 ms budget' took 304ms in full npm test and 95-428ms alone with --test-concurrency=1, tracking host load average 137-213 on 16 cores.

> **+1** by `bob-cli-o6.6.1.land` · 2026-11-21 14:54:32 EST
> **Observed since:** 2026-11-21 14:43:11 EST
>
> Proposed by bob-cli-o6.6.1.5 note #4, triaged by the bob-cli-o6.6.1 land agent: on the final integrated bob-plugins tree (cdd9df7 + 240k fix), one full npm test run failed test-ledger-tools-frees-marks.cjs '200-link / 2000-task build' at 37 ms vs 25 ms under load average ~133; the same test passed 3/3 alone, and a third full run on the same tree was 8246/0. Evidence file:explicit:282423e57c9f033d6cf61ecc (final2-npm-test*.log).
>
> **References:** file:explicit:282423e57c9f033d6cf61ecc

> **+1** by `bob-cli-oj.5.1.land` · 2026-11-21 16:08:33 EST
> **Observed since:** 2026-11-21 16:00:07 EST
>
> bob-cli-oj.5.1 landing triage: three independent full-npm-test failures of scripts/test-ledger-tools-frees-marks.cjs:481 on bob-plugins during the group-rail epic, each passing in isolation on the unchanged tree: bob-cli-oj.5.1.1 (73 ms vs 25 ms, base 7b44b29+row-kit), bob-cli-oj.5.1.3 (40 ms, 63e2f64+record-rail), bob-cli-oj.5.1.4 (51 ms, fb30f8d+rail-proof; merged-tree rerun 8282/0).

> **+1** by `bob-cli-oo.land` · 2026-11-21 16:39:20 EST
> **Observed since:** 2026-11-21 16:10:35 EST
>
> bob-cli-oo landing (proposed by bob-cli-oo.2 #3 and bob-cli-oo.4 #3): full npm test on bob-plugins 604c8a9a + landing edits failed 'perf — one build over a 200-link ledger stays under 25 ms' (407 ms) at load average 134.8; isolated node --test scripts/test-ledger-tools-frees-marks.cjs passes. Unrelated to bank code.

> **+1** by `bob-cli-om.land` · 2026-11-21 16:57:03 EST
> **Observed since:** 2026-11-21 16:24:23 EST
>
> bob-cli-om.land full npm test on bob-plugins ae305a32 + landing edits (2026-11-21 ~21:47Z, apollo load avg ~130): 200-link / 2000-task build stays within the 25 ms budget failed at 356 ms; passed 40/40 rerun alone with test-ledger-tools-event-link-times.cjs. Same flake also reported by om.4 #3, om.5 #1, om.6 #3, om.7 #3, om.10 #4.

> **+1** by `bob-cli-oj.land` · 2026-11-21 20:50:41 EST
> **Observed since:** 2026-11-21 20:16:47 EST
>
> bob-cli-oj.land 2026-11-21 on athena, bob-plugins 28d76fd plus an unrelated 242e Done-placement fix: full npm test 8540 tests, 3 fail, all wall-clock; frees-marks '200-link / 2000-task build stays within the 25 ms budget' failed under the parallel suite and passed 17/17 run alone (node --test scripts/test-ledger-tools-frees-marks.cjs). Also proposed by bob-cli-oj.1--1 note #9.

> **+1** by `bob-cli-on.10.1.land` · 2026-11-21 22:18:04 EST
> **Observed since:** 2026-11-21 22:10:47 EST
>
> Reproduced three times during epic bob-cli-on.10.1 on athena under full npm test load: scripts/test-ledger-tools-frees-marks.cjs '200-link / 2000-task build stays within the 25 ms budget' failed (bob-cli-on.10.1.1 note #3; bob-cli-on.10.1.3 note #2: 71 ms; bob-cli-on.10.1.4 note #2: 56 ms at load avg ~17) and passed 3/3 when run alone on the same tree. None of those phases touched bob-ledger-tools.

> **+1** by `bob-cli-oz.land` · 2026-11-22 08:19:51 EST
> **Observed since:** 2026-11-22 08:10:28 EST
>
> bob-cli-oz phases (proposed by bob-cli-oz.2--2 note #2, bob-cli-oz.4 note #3, bob-cli-oz.7 note #7): scripts/test-ledger-tools-frees-marks.cjs 25 ms budget failed inside full parallel bob-plugins npm test (255 ms phase tree monitor g1zy1a0hhg1m; 87 ms clean base monitor gete0w5b2qb4; 112 ms on oz.4 tree), passed alone; frees-marks code untouched by those phases.

> **+1** by `fn` · 2026-11-22 12:01:30 EST
> **Observed since:** 2026-11-22 11:38:41 EST
>
> 2026-11-22 oz completion on athena, Node v20.19.2, bob-plugins 9b4bc2ca plus taskLinks-only edits: full npm test failed frees-marks 200-link/2000-task at 46 ms versus 25 ms. Ledger production/test files are unchanged. Full raw log: /tmp/oz-finish.Ue00PF/initial-full-test.log; attached excerpt preserves the failure and counts.
>
> **References:** file:explicit:188a5892081fc88c43d02905

> **+1** by `1f9--code` · 2026-11-22 18:05:44 EST
> **Observed since:** 2026-11-22 17:39:00 EST
>
> Independent 2026-11-22 reproduction on the unchanged bob-plugins tree: the full unit gate had a timing failure; rerunning npm run test:unit identified this node at 86 ms against 25 ms. The focused serial rerun passed it; observed exact-node rate is 1 failure in 2 identified attempts (one suite-loaded unit rerun, one serial pass). The change did not touch ledger-tools or this test.
>
> **References:** file:explicit:77d4ba946d61715fbf674abb

> **+1** by `bob-cli-on.11.1.6` · 2026-11-22 18:44:09 EST
> **Observed since:** 2026-11-22 17:03:50 EST
>
> Independent 2026-11-22 reproduction during this bob-plugins repair: a suite-loaded unit run failed the 200-link/2000-task frees-marks test at 63 ms (25 ms budget), with 8,826 unit passes and all 17 separate perf tests passing. A second suite-loaded unit run failed at 49 ms; the isolated file passed 17/17 and measured 16.878 ms. This change did not modify ledger-tools or this test.
>
> **References:** file:explicit:126e4722920ec437412c1a5b

> **+1** by `bob-cli-on.11.1.7.2--2` · 2026-11-22 21:30:35 EST
> **Observed since:** 2026-11-22 21:19:55 EST
>
> 2026-11-23 bob-plugins full npm test failed the existing single-sample wall-clock node at 28.1 ms against 25 ms; the same unchanged timing files passed in an isolated serial rerun (event-link-times 3.8 ms; frees-marks 17.9 ms, 40/40 tests). This matches the tracked full-suite load flake. Full-suite failure evidence: file:monitor-retained-log:qh70e1ppjyyr.
>
> **References:** file:monitor-retained-log:qh70e1ppjyyr

> **+1** by `bob-cli-on.11.1.7.2--3` · 2026-11-22 22:50:40 EST
> **Observed since:** 2026-11-22 22:24:52 EST
>
> On the integrated bob-plugins tree, full npm test failed only '200-link / 2000-task build stays within the 25 ms budget' at 99 ms; node --test scripts/test-ledger-tools-frees-marks.cjs passed 17/17 on the same tree (the failing node measured 22.58 ms). This independently reproduces the tracked full-suite timing flake; the requirement-card changes do not touch ledger-tools.
>
> **References:** file:explicit:9b5706bffebea9355fd829cf

> **+1** by `bob-cli-on.11.1.7.2--6` · 2026-11-23 00:08:27 EST
> **Observed since:** 2026-11-23 00:06:16 EST
>
> 2026-11-23 final gate monitor 16hpvrb8fdz2 on the integrated bob-plugins tree: full npm test failed this exact 200-link/2000-task frees-marks 25 ms node at 65 ms; its isolated same-file control passed, measuring 18.3 ms, and the full 40-test control passed. The only raw plugin-suite failures were the two tracked 25 ms ledger timing nodes; all adjusted plugin gates and bob-cli just check passed.
>
> **References:** file:monitor-retained-log:16hpvrb8fdz2

> **+1** by `bob-cli-pf.4.1.land` · 2026-11-23 03:05:40 EST
> **Observed since:** 2026-11-23 02:52:29 EST
>
> Epic bob-cli-pf.4.1 phases .1-.6 each hit scripts/test-ledger-tools-frees-marks.cjs:481 in full bob-plugins npm test on apollo (150, 78, 310, 198 ms vs 25 ms; 175 ms on clean pre-phase base) without touching frees-marks code; isolated reruns pass. Proposed in pf.4.1.1 note #1, pf.4.1.3 note #1, pf.4.1.4 note #1.

> **+1** by `bob-cli-pf.4.1.7.land` · 2026-11-23 11:28:11 EST
> **Observed since:** 2026-11-23 11:21:04 EST
>
> Landing triage of bob-cli-pf.4.1.7.4 proposal #6 and pf.4.1.7.3 final acceptance: full npm test failed frees-marks timing while unchanged affected suites passed 40/40 in isolation. Evidence report file:explicit:8fc60a0e749f3dac06629c1b and raw archive file:explicit:f6260a2e647be44fbff28af9 preserve nonzero broad-suite exits and successful isolation. Same tracked load-sensitive bound; no new task.
>
> **References:** file:explicit:8fc60a0e749f3dac06629c1b

> **+1** by `bob-cli-pq.land` · 2026-11-23 14:57:46 EST
> **Observed since:** 2026-11-23 14:42:15 EST
>
> bob-cli-pq.3 (note #6/#8, PROPOSED FOLLOW-UP via bob-cli-pq.land): full bob-plugins npm test on b75ed489+pq.3 hit frees-marks 43ms >25ms; the same file passed serially on the unchanged implementation. pq.3 changed no frees-marks code.

> **+1** by `bob-cli-pf.5.1.land` · 2026-11-23 20:23:30 EST
> **Observed since:** 2026-11-23 20:08:57 EST
>
> bob-cli-pf.5.1 landing triage: frees-marks 25ms budget failed under full bob-plugins npm test in pf.5.1.2 note #2 (102ms, 20.1ms isolated) and pf.5.1.4 note #1 (~360-575ms, 40/40 isolated) on property-editor trees that never touch frees-marks.

> **+1** by `bob-cli-pf.6.1.land` · 2026-11-24 09:09:32 EST
> **Observed since:** 2026-11-24 09:03:47 EST
>
> Relayed by bob-cli-pf.6.1 land from child PROPOSED FOLLOW-UP notes (pf.6.1.1 #2, pf.6.1.2 #2): scripts/test-ledger-tools-frees-marks.cjs 200-link/2000-task 25 ms budget failed under full bob-plugins npm test on apollo at 169 ms and ~480 ms, passing in isolation (40/40 across both flake files) and failing identically on the clean base tree. Not caused by the frontmatter takeover epic.

> **+1** by `bob-cli-pl.1--4` · 2026-11-24 12:31:58 EST
> **Observed since:** 2026-11-24 11:51:26 EST
>
> Independent reproduction during bob-plugins conflict repair onto 21bbd30c: final npm test unit stage had 9258 pass, 2 timing failures, 5 skip; this exact 200-link/2000-task node measured 133 ms against 25 ms. The serial performance stage passed 26/26. On the unchanged final tree, node --test --test-concurrency=1 scripts/test-ledger-tools-event-link-times.cjs scripts/test-ledger-tools-frees-marks.cjs passed 40/40, including the original frees-marks budget assertion. Timing node and production code were unchanged by the repair.

> **+1** by `bob-cli-pl.4.1.land` · 2026-11-24 14:11:37 EST
> **Observed since:** 2026-11-24 14:06:01 EST
>
> Proposed by bob-cli-pl.4.1.1 note #4 and echoed by bob-cli-pl.4.1.3 #3: frees-marks 200-link/2000-task 25ms assertion failed under full-suite load (149ms in presentation phase), then passed in isolation. Epic commits do not change this timing node or production implementation. Relayed phase evidence; no new full-suite reproduction claimed.

> **+1** by `bob-cli-px.land` · 2026-11-24 16:36:13 EST
> **Observed since:** 2026-11-24 16:11:44 EST
>
> bob-cli-px phases reproduced it independently in bob-plugins full npm test on athena, 2026-11-24, with the test and ledger code unchanged. px.3 note #1: test-ledger-tools-frees-marks.cjs 200-link/2,000-task build measured 32 ms, then 25 ms against the 25 ms budget (42.2 ms TAP), and passed at 19.5 ms in isolation. px.4 note #1: it flaked again under the full suite and isolated reruns passed. Impact: it blocks a green full npm test for unrelated plugin epics.

> **+1** by `bob-cli-pw.land` · 2026-11-25 08:14:03 EST
> **Observed since:** 2026-11-25 07:28:23 EST
>
> Independent report from bob-cli-pw.7 note #1 (2026-11-25, bob-plugins clean base before c1819664), relayed by the bob-cli-pw land agent; not caused by the meeting epic. full npm test: Frees Marks build measured 132 ms vs 25 ms; passed in isolation.

> **+1** by `bob-cli-ph.7.1.land` · 2026-11-25 13:13:08 EST
> **Observed since:** 2026-11-25 13:06:31 EST
>
> Triaged proposing bead bob-cli-ph.7.1.4 note #4: full npm test reported frees-marks 200-link/2000-task 25ms budget failure. Independent unchanged 8254caa4 control: event-link-times, frees-marks and relation-chips suites pass 68/68 together. Same existing parallel-load measurement issue, no new task.

> **+1** by `bob-cli-q6.1` · 2026-11-25 13:56:51 EST
> **Observed since:** 2026-11-25 12:53:27 EST
>
> Independent 2026-11-25 run during bob-plugins conflict repair: the full  run failed  at 36 ms vs the 25 ms budget; the focused unchanged rerun passed 17/17, measuring that node at 18.49 ms. One failure under suite load and one isolated pass; no frees-marks source or test changes were made.

> **+1** by `1gb--2` · 2026-11-26 06:01:14 EST
> **Observed since:** 2026-11-26 05:47:52 EST
>
> Independent reproduction on bob-plugins 4ae966f4: concurrent npm test + npm run validate produced one failure at scripts/test-ledger-tools-frees-marks.cjs:481 (27.829 ms CPU vs 25 ms); the unchanged file passed all 17 tests alone, measuring 18.094 ms. The serial performance suite passed 26/26. No frees-marks code changed.
>
> **References:** file:explicit:6d68ad6a6cb26488798b1d35

> **+1** by `bob-cli-ph.land` · 2026-11-26 07:30:09 EST
> **Observed since:** 2026-11-26 06:52:52 EST
>
> Relayed by bob-cli-ph.land from proposing bead bob-cli-ph.2 note #1: full bob-plugins npm test on a73f70bf (2026-11-23) failed test-ledger-tools-frees-marks.cjs:481 '200-link / 2000-task build stays within the 25 ms budget' at 201 ms (183 ms on clean pre-fix tree); isolated rerun passed. Not caused by the true-case drawer epic.

> **+1** by `bob-cli-q5.5.1.3` · 2026-11-26 17:41:10 EST
> **Observed since:** 2026-11-26 16:24:02 EST
>
> Independent reproduction on the final bob-plugins integration (2026-11-26): the full npm test unit stage failed the exact 200-link / 2000-task build CPU assertion at 35.942 ms against its 25 ms budget; 10,099 other unit tests passed and 4 were skipped. The serial performance suite passed 26/26. On the unchanged tree, the focused node --test run of this exact test passed at 23.648 ms. This matches the existing parallel-suite CPU-budget flake and was not caused by edits to the frees-marks implementation or test.
>
> **References:** file:explicit:efce786f012482b7c4ed728b

> **+1** by `bob-cli-qm.7--1` · 2026-11-26 18:55:40 EST
> **Observed since:** 2026-11-26 18:24:22 EST
>
> Independent 2026-11-26 bob-plugins validation reproduction: npm run test:unit failed scripts/test-ledger-tools-frees-marks.cjs:481 at 27.037 ms CPU against 25 ms; unchanged-tree node --test scripts/test-ledger-tools-frees-marks.cjs passed 17/17 at 16.221791 ms. This merge did not change the frees-marks test or implementation; same suite-load CPU-budget flake.
>
> **References:** file:explicit:0ced00025da442945197a080

> **+1** by `bob-cli-q5.6.1.land` · 2026-11-27 07:01:44 EST
> **Observed since:** 2026-11-27 06:34:34 EST
>
> Independent repro from bob-cli-q5.6.1 land: full bob-plugins npm test (22x CPU parallel, c6a979eb + landing test fixes) failed scripts/test-ledger-tools-frees-marks.cjs '200-link / 2000-task build stays within the 25 ms budget' with 'synthetic build used 27.094 ms CPU (budget 25 ms)'; the same node then passed 3/3 in isolation on the unchanged tree. The snooze epic did not touch the frees-marks path.

> **+1** by `bob-cli-qp.land` · 2026-11-27 08:14:42 EST
> **Observed since:** 2026-11-27 08:05:17 EST
>
> Independent observation from bob-cli-qp.5 (Ref Card readouts, proposed in its note #1, triaged by bob-cli-qp.land): on 2026-11-26 ~21:10Z the full bob-plugins npm run test:unit failed scripts/test-ledger-tools-frees-marks.cjs on its 25 ms budget at 26.7 ms; isolated reruns passed on both the qp.5 tree and the clean base, so the change did not cause it. Same single-sample wall-clock node this task tracks.

## References

- [bead:bob-cli-im.4](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-im/bob-cli-im.4.md)
- file:monitor-retained-log:kchgevk2nxvh
- file:explicit:b86d31a83214256d04449303
- file:explicit:282423e57c9f033d6cf61ecc
- file:explicit:188a5892081fc88c43d02905
- file:explicit:77d4ba946d61715fbf674abb
- file:explicit:126e4722920ec437412c1a5b
- file:monitor-retained-log:qh70e1ppjyyr
- file:explicit:9b5706bffebea9355fd829cf
- file:monitor-retained-log:16hpvrb8fdz2
- file:explicit:8fc60a0e749f3dac06629c1b
- file:explicit:6d68ad6a6cb26488798b1d35
- file:explicit:efce786f012482b7c4ed728b
- file:explicit:0ced00025da442945197a080

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-io: frees-marks 200-link/2000-task 25ms wall-clock budget flakes under parallel suite load [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1cv--1][1] | Classify final full-suite timing failures against exact known nodes and retired umbrellas | 1 |
| read-by | [agent:1f9--code][2] | Check whether this existing flake tracks the exact frees-marks timing failure | 1 |
| read-by | [agent:1gb--2][3] | Compare the existing timing-bound flake report with the current reproduction before corroborating | 1 |
| read-by | [agent:bob-cli-kr.4.1.land][4] | Recheck follow-up tracker state for kr.4.1 landing triage | 1 |
| read-by | [agent:bob-cli-kx.3.1.land][5] | Check whether observed timing flakes and nav-hotkeys budget are already tracked | 1 |
| read-by | [agent:bob-cli-lj.4--1][6] | Match clean-base frees marks 200-link timing failure to existing tracking | 2 |
| read-by | [agent:bob-cli-lm.2][7] | Confirm the existing tracker for the frees-marks wall-clock assertion failure | 1 |
| read-by | [agent:bob-cli-mf.land][8] | Check status of matching pre-existing failure task | 1 |
| read-by | [agent:bob-cli-mr.1][9] | checking if timing flake covers off-clock-link-chips | 1 |
| read-by | [agent:bob-cli-ms.4][10] | Need status of frees-marks flake bead | 1 |
| read-by | [agent:bob-cli-ms.8.1--1][11] | Check whether this existing bead tracks the full-suite performance budget failures before adding a proposed follow-up | 1 |
| read-by | [agent:bob-cli-ms.land][12] | Check perf-flake task status for ms follow-up triage | 2 |
| read-by | [agent:bob-cli-n7.land][13] | Confirm source task status for n7 landing verification | 1 |
| read-by | [agent:bob-cli-n7.land--a][13] | Check current status, epic ownership, and triage notes from 2026-11-17 onward | 6 |
| read-by | [agent:bob-cli-na.land][14] | Check existing timing-flake task for corroboration of na.6/na.7 follow-ups | 1 |
| read-by | [agent:bob-cli-nj.2][15] | Need to confirm the exact frees-marks performance failure tracked by this task. | 1 |
| read-by | [agent:bob-cli-nu.4.1.1][16] | Identify which existing beads track the baseline docs URL and 25ms perf failures to cite in follow-up notes | 1 |
| read-by | [agent:bob-cli-nu.4.1.4][17] | Confirm candidate duplicate for flake/docs-check report from bob-plugins conflict repair | 1 |
| read-by | [agent:bob-cli-nu.4.1.land][18] | Check status of tracker cited by bob-cli-nu.4.1 phase follow-up notes | 1 |
| read-by | [agent:bob-cli-nu.5][19] | Check the ledger perf flake bead tracking the 25 ms budget failure | 1 |
| read-by | [agent:bob-cli-o6.6.1.land][20] | Check existing +1 reporters and notes before corroborating from the o6.6.1 landing | 1 |
| read-by | [agent:bob-cli-oj.7][21] | Identify which existing task beads track the gate failures I hit (timing flake, docs budgets, yaml-done-returns) so I cite them | 2 |
| read-by | [agent:bob-cli-oj.land][22] | Check whether it already tracks a bob-cli-oj follow-up before corroborating | 1 |
| read-by | [agent:bob-cli-om.land][23] | Confirm the frees-marks perf flake task before corroborating | 1 |
| read-by | [agent:bob-cli-on.11.1.7.2--2][24] | Confirm the tracked frees-marks timing flake covers this failed perf assertion | 2 |
| read-by | [agent:bob-cli-on.11.1.7.2--3][24] | Inspect newest timing-flake evidence entries before recording this monitor's result | 2 |
| read-by | [agent:bob-cli-on.11.1.7.2--4][24] | Need the existing ledger timing-flake scope before appending fresh evidence from the final-gates run. | 2 |
| read-by | [agent:bob-cli-on.11.1.7.2--5][24] | Need the canonical frees-marks timing tracker summary for classifying this exact gate node | 2 |
| read-by | [agent:bob-cli-pf.5.1.2][25] | Cite tracker for frees-marks flake | 1 |
| read-by | [agent:bob-cli-pf.5.1.land][26] | Triage pf.5.1 flaky-test follow-ups against existing tracking beads | 1 |
| read-by | [agent:bob-cli-pf.6.1.land][27] | Check whether pf.6.1 evidence is already recorded | 2 |
| read-by | [agent:bob-cli-ph.land][28] | Check whether ph.2 #1 frees-marks 25ms flake is this report | 1 |
| read-by | [agent:bob-cli-pl.1--4][29] | Compare exact timing failures from plugin rebase verification against known flakes | 1 |
| read-by | [agent:bob-cli-pl.6.1.5--2][30] | Identify existing tracker for frees-marks timing flake | 1 |
| read-by | [agent:bob-cli-pq.land][31] | Check whether pq.3 frees-marks timing flake duplicates this task | 1 |
| read-by | [agent:bob-cli-pw.7][32] | Confirm the existing tracker and scope for the Frees Marks full-suite timing failure | 2 |
| read-by | [agent:bob-cli-q5.5.1.3][33] | Confirm the existing frees-marks performance flake matches the final npm test failure | 1 |
| read-by | [agent:bob-cli-q5.6.1.land][34] | Candidate duplicate for frees-marks perf flake | 1 |
| read-by | [agent:bob-cli-qm.7--1][35] | Check whether the existing frees-marks CPU budget flake matches this independent reproduction | 1 |
| read-by | [agent:bob-cli-qp.land][36] | Need the candidate report to judge duplication with a bob-cli-qp follow-up | 1 |
| read-by | [agent:bob-cli-r7.3][37] | x | 6 |
| read-by | [agent:bob-cli-r7.land][38] | Confirm the epic-owned task bead closed with a verification note | 2 |
| read-by | [agent:fa--code][39] | Confirm this is the same frees-marks 25 ms flake before corroborating | 1 |
| read-by | [agent:fn][40] | Check prior timing-flake reports before recording independent athena verification evidence | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1cv.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1f9.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1gb.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kr.4.1.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kx.3.1.land.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-lj.4.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-lm.2/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mf.land/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mr.1/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ms.4/README.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ms.8.1.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ms.land/README.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n7.land.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-na.land/README.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nj.2/README.md
[16]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nu.4.1.1/README.md
[17]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nu.4.1.4/README.md
[18]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nu.4.1.land/README.md
[19]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nu.5/README.md
[20]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-o6.6.1.land/README.md
[21]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-oj.7/README.md
[22]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-oj.land.md
[23]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-om.land/README.md
[24]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-on.11.1.7.2.md
[25]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pf.5.1.2/README.md
[26]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pf.5.1.land/README.md
[27]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pf.6.1.land/README.md
[28]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ph.land/README.md
[29]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-pl.1.md
[30]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-pl.6.1.5.md
[31]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pq.land/README.md
[32]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pw.7/README.md
[33]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-q5.5.1.3/README.md
[34]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-q5.6.1.land.md
[35]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-qm.7.md
[36]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-qp.land/README.md
[37]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-r7.3/README.md
[38]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-r7.land.md
[39]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.fa.md
[40]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.fn/README.md

<!-- sase:referenced-by:end -->
