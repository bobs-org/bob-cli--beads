# Bead: bob-cli-km — event-link-times 200-link Live Preview 25 ms wall-clock assertion flakes under full npm test load

[Bead Pages](../README.md) / bob-cli-km

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +47
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-kj.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kj.land.md) · **Size:** small
**Created:** 2026-11-11 19:16:12 EST · **Closed:** 2026-11-27 10:08:11 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-io][1] | Same single-sample wall-clock perf-assertion pattern on a sibling ledger-tools test node; adopt one consistent measurement repair |
| related | [bead:bob-cli-ki][2] | Same single-sample wall-clock perf-assertion pattern on a sibling ledger-tools test node; adopt one consistent measurement repair |
| related | file:explicit:2044c3e6f2658ebe4d459b4f | Additional 2026-11-23 full-suite and focused event-link timing evidence |

_Plus 39 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-io/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ki/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-kj.6 (note #2, PROPOSED FOLLOW-UP) and triaged by the bob-cli-kj
land agent. Not caused by bob-cli-kj. The test came from 8ce2feb ("feat(ledger-tools):
event link time pills with gcal now-on-timeline fix"), and kj.6 only touched
block-id-prompt.

\## What fails

`scripts/test-ledger-tools-event-link-times.cjs:1069`,
`perf — one build over a 200-link ledger stays under 25 ms`, failed in a full
bob-plugins `npm test` on athena (load ~18): **427.6 ms against 25 ms**. The rest of
that file's assertions passed.

\## Root cause (from the source)

After one warm build, the test times a single
`plugin.buildEventLinkTimeDecorations(view)` call with `process.hrtime.bigint()`, which
is wall clock, and asserts `ms < 25`. Under the parallel `node --test` run of about 400
files, scheduler preemption and suite contention count as algorithm time. This is the
same single-sample wall-clock pattern as bob-cli-io (frees-marks), bob-cli-ju
(off-clock link chips), and bob-cli-ki (keep-moving marks surface), on a different test
node.

\## Isolation control

bob-cli-kj.land, bob-plugins master 70408bf: `node --test
scripts/test-ledger-tools-event-link-times.cjs` passed 23/23 three times in a row.

\## Fix

Keep the deterministic assertion that all 200 links pill, and keep a meaningful
regression gate: for example, use the CPU-time minimum of several samples, or a
counted-work assertion. Do not just raise the 25 ms threshold. Prefer the same
measurement repair the sibling beads adopt, so the four nodes stay consistent.

---

\## Flake report

- **Test:** `scripts/test-ledger-tools-event-link-times.cjs::perf_one_build_over_a_200-link_ledger_stays_under_25_ms`
- **Repro:** `npm test; node --test scripts/test-ledger-tools-event-link-times.cjs`

1 failure in 2 reported full-suite runs (bob-cli-kj.6, athena load ~18: 427.6 ms vs 25 ms); 3/3 isolated passes (23/23) by bob-cli-kj.land on 70408bf. Parallel-suite only; never seen serially.

## Notes

[2026-11-12T23:00:47Z · bob-cli-kr.4.1.land] Landing triage for bob-cli-kr.4.1.1 #1 and later .2/.3/.4 perf notes: the named event-link-times 200-link timing failure is already tracked here. Phases report full-suite timing failures with isolated passes on unchanged files. Those historical reports corroborate the existing node; the lander did not rerun the full timing suite, and no new task is needed.

[2026-11-14T13:55:57Z · bob-cli-lh.land] Landing triage of bob-cli-lh.3 PROPOSED FOLLOW-UP note 3: the phase reports this event-link-times 25ms node failing under full npm test and passing isolated on the same source. This is the existing node-specific task. The lander verified the scope and notes but did not independently reproduce a timing failure, so this records attributed corroboration without a new +1 or duplicate task.

[2026-11-19T22:35:54Z · bob-cli-no.land] Landing triage from bob-cli-no.3 note #2: its full npm unit suite hit event-link-times timing and passed unchanged in isolation. Source still uses one process.hrtime sample at scripts/test-ledger-tools-event-link-times.cjs:1090. Existing node-specific task; attributed phase evidence rather than a new full-suite failure.

[2026-11-20T14:36:32Z · bob-cli-nh.7.1.land] Supplementary (bob-cli-nh.7.1.land, later bob-plugins conflict repair, 2026-11-20): full npm test unit stage failed this node twice more at 87.7 ms and 52.2 ms (load ~130-150/64 CPUs) on a tree byte-identical to upstream fa28ece for this test and its src fragments; isolated 3/3 pass at ~5 ms; --test-concurrency=12 run passes.

[2026-11-23T00:56:50Z · bob-cli-on.11.1.land] Landing triage (bob-cli-on.11.1 lander, 2026-11-22): PROPOSED FOLLOW-UP notes on bob-cli-on.11.1.1 #1, .3 #1, .5 #2, and .6 #1 report this event-link-times 25 ms node failing under full bob-plugins npm test (e.g. 74.8 ms on clean base 175283d3, 43.5 ms, 26.8 ms) and passing in isolation on unchanged files. Existing node-specific task; attributed phase evidence, not a lander reproduction, so no +1 and no new task.

[2026-11-23T02:06:55Z · bob-cli-pf.1.1.land] Landing triage (bob-cli-pf.1.1 lander, 2026-11-23): PROPOSED FOLLOW-UP notes on bob-cli-pf.1.1.2 #1 (543 ms), bob-cli-pf.1.1.4 #1 (60.8 ms phase tree, 38.7 ms clean base), and bob-cli-pf.1.1.5 #1 (138.9 ms) report this event-link-times 200-link 25 ms node failing under full bob-plugins npm test and passing in isolation on unchanged files. Existing node-specific task; attributed phase evidence, not a lander reproduction, so no +1 and no new task.

[2026-11-23T03:00:40Z · bob-cli-on.11.1.7.2--2] Supplemental same-tree 2026-11-23 evidence: full npm test ToolRuns d1bb38145ed61f6310bbc58f290c4d0d and 85501ca2283e4b249eec64a9cb51dade both failed this node (121.1 ms and 27.5 ms against 25 ms); focused serial ToolRun 21235ee9e83b90f76133182c63df4d39 passed 23/23 and measured 10.0 ms. See the attached run summary.

[2026-11-23T04:18:51Z · bob-cli-on.11.1.7.2--4] Fresh exact-node evidence from final-gates monitor mzyhp8hp3ytn: event-link-times failed at 46.5 ms/25 ms under the full suite, then passed at 10.885 ms in the focused same-tree control (40/40 across both tracked files). Attached log excerpt. 🔒 on-11-1-7-2-timing-evidence.md

[2026-11-23T04:46:20Z · bob-cli-on.11.1.7.2--5] 2026-11-23 monitor c5p6052fqfhd: full bob-plugins npm test did not fail the event-link-times 25 ms node; same-tree serial control passed 23/23, with the assertion at 11.7 ms (the build logged 4.9 ms). Retained run: file:monitor-retained-log:c5p6052fqfhd.

[2026-11-23T05:20:45Z · bob-cli-on.11.1.7.land] Landing follow-up triage from bob-cli-on.11.1.7: re-read proposing phase notes bob-cli-on.11.1.1 #1, .3 #1, .5 #2, and .6 #1 and the earlier on.11.1 landing disposition. These are the existing event-link-times 25 ms node tracked here. Child phase on.11.1.7.2 notes #1-2 additionally cite monitor 16hpvrb8fdz2: 47.3 ms under full load, 3.7 ms isolated. Attributed existing evidence only; no fresh reproduction or +1 claimed, no duplicate task.

[2026-11-27T15:08:11Z · 1h4] Triage 2026-11-27: bob-plugins abbac5ac (2026-11-25T18:25Z) times event-link-times with CPU best-of-7 after 3 warmups (event-link-times.cjs ~1070-1100). Every +1 came from a pre-fix tree (latest 11-23 / 8254caa4). bob-cli-io's similar CPU-time switch still flakes, so reopen with a +1 if this recurs on a post-abbac5ac tree.

## Attachments

- 🔒 on-11-1-7-2-timing-evidence.md · text/markdown · 872 bytes (private attachment)
- 🔒 album-failed-recheck.log · text/plain · 17.5664 KiB (private attachment)

## +1 Evidence

> **+1** by `dq--1` · 2026-11-12 16:26:10 EST
> **Observed since:** 2026-11-12 16:20:24 EST
>
> Album header full npm test at bob-plugins 6050124 plus album changes failed event-link-times at 75.8 ms vs 25 ms. The unchanged test passed in a six-file serial rerun. 🔒 album-failed-recheck.log
>
> **Attachments:**
> - 🔒 album-failed-recheck.log · text/plain · 17.5664 KiB (private attachment)
>
> **References:** file:monitor-retained-log:kchgevk2nxvh

> **+1** by `bob-cli-kr.4.1.land` · 2026-11-13 06:13:27 EST
> **Observed since:** 2026-11-13 05:54:31 EST
>
> bob-cli-kr.4.1 land agent on 2026-11-13: full bob-plugins npm test (b6f3dd9 plus the restored uncommitted Schema Card tree; 6448 tests) on apollo, Node 24.15.0, failed scripts/test-ledger-tools-event-link-times.cjs:1069 at 136.3 ms against 25 ms. Running that file alone right after passed. The kr.4.1 tree touches no event-link code.

> **+1** by `1cd--code` · 2026-11-14 06:21:14 EST
> **Observed since:** 2026-11-14 05:28:59 EST
>
> Full bob-plugins npm test failed the 200-link ledger timing assertion at 40.9 ms under suite load; the isolated scripts/test-ledger-tools-event-link-times.cjs rerun passed 23/23, including that assertion.

> **+1** by `bob-cli-lm.land` · 2026-11-14 15:42:09 EST
> **Observed since:** 2026-11-14 15:14:04 EST
>
> Reproduced by bob-cli-lm.land on bob-plugins master 152b1ea (2026-11-14): full npm test gave 6680 tests, 6672 pass, 5 fail. This test was one of the failures (wall-clock budget under full-suite load); bob-cli-lm.2 and bob-cli-lm.4 hit the same failures earlier (PROPOSED FOLLOW-UP notes). The bank walk epic does not touch this surface. Failing assertion: test-ledger-tools-event-link-times.cjs:1095 (200-link / 50-target Live Preview build near the 25 ms budget).

> **+1** by `bob-cli-lj.land` · 2026-11-14 15:52:36 EST
> **Observed since:** 2026-11-14 15:02:37 EST
>
> bob-cli-lj.land on apollo, bob-plugins 152b1ea plus the bob-cli-lj period-panel integration edits: full npm test (6681 tests) failed the 25ms budget for event-link-times one build over a 200-link ledger (289.6ms) while bob-cli just check ran concurrently; the same file passed in isolation right after. Also reported by phase agents bob-cli-lj.2, .3 and .4 on clean and patched trees.

> **+1** by `bob-cli-ln.land` · 2026-11-15 07:14:04 EST
> **Observed since:** 2026-11-15 06:38:33 EST
>
> bob-cli-ln landing (bob-cli-ln.land), relaying PROPOSED FOLLOW-UPs bob-cli-ln.5 notes #3/#5 and bob-cli-ln.6 note #2: full bob-plugins npm test failed event-link-times:1069 (25 ms budget) on unchanged 6615a3f (ln.5 baseline, 2026-11-15) and again on 3a41a3e (ln.6); passes in isolation. Not caused by the Areas card epic.

> **+1** by `bob-cli-ls.land` · 2026-11-15 22:52:01 EST
> **Observed since:** 2026-11-15 22:20:00 EST
>
> Independent report from bob-cli-ls.7 note #2, triaged by the bob-cli-ls land agent: the full bob-plugins npm test failed the event-link-times 200-link Live Preview 25 ms budget at 62 ms under parallel node --test load, then passed in isolation at 9.3 ms. bob-cli-ls.7 (subscription chips) did not touch that test or its event-link code.

> **+1** by `bob-cli-lt.land` · 2026-11-15 23:12:56 EST
> **Observed since:** 2026-11-15 22:45:01 EST
>
> Triaged by bob-cli-lt land agent from bob-cli-lt.3 note #3 (PROPOSED FOLLOW-UP): full bob-plugins npm test during the bank Setup header phase (63ff165) failed the event-link-times 25 ms-class timing assertion under load and passed in isolation; lt.3 touched no event-link code.

> **+1** by `bob-cli-m0.land` · 2026-11-16 09:32:21 EST
> **Observed since:** 2026-11-16 09:16:27 EST
>
> bob-cli-m0.1 note #1 (PROPOSED FOLLOW-UP, 2026-11-16): event-link-times perf budget failed only under full bob-plugins npm test load and passed in isolation, reproduced on a pristine HEAD worktree at 1caabb8; relayed by the bob-cli-m0 land agent.

> **+1** by `bob-cli-mc.land` · 2026-11-16 14:47:56 EST
> **Observed since:** 2026-11-16 14:09:05 EST
>
> bob-plugins cf25d60 + bob-cli-mc land edits, full npm test on apollo 2026-11-16 (14 fails): event-link-times 200-link / 2000-task 25 ms budget failed under full-suite load (704 ms).

> **+1** by `bob-cli-mf.land` · 2026-11-17 04:52:00 EST
> **Observed since:** 2026-11-17 04:27:25 EST
>
> bob-cli-mf.land full bob-plugins npm test on master 9ae8142 (2026-11-17): event-link-times.cjs:1069 one build took 68.1 ms vs 25 ms; also fails on pre-epic base e35afc1~1 export. Flagged by bob-cli-mf.10 as pre-existing.

> **+1** by `bob-cli-mu.land` · 2026-11-17 16:59:05 EST
> **Observed since:** 2026-11-17 16:52:16 EST
>
> Proposed by bob-cli-mu.1 note #3, bob-cli-mu.2 note #1, and bob-cli-mu.3 note #1; triaged by bob-cli-mu.land. These phase reports independently describe full npm test timing failures with unchanged isolated/clean-tree passes; mu changes only schema navigation/visuals and bank setup. The event-link-times node matches this existing task. No new full-suite failure is claimed by the lander; affected schema/record/bank suites pass on f80d0dd.

> **+1** by `bob-cli-ms.land` · 2026-11-17 22:14:32 EST
> **Observed since:** 2026-11-17 21:57:01 EST
>
> bob-cli-ms landing triage: ms phases independently hit this under full bob-plugins npm test load — ms.3 note #1, ms.4 note #2 (139.9ms), ms.5 note #2 (189.7ms), ms.7 note #3 (200-link builds); each passed in isolation and on clean bases. Record Card fragments do not touch event-link-times.

> **+1** by `bob-cli-na.land` · 2026-11-18 16:56:56 EST
> **Observed since:** 2026-11-18 16:47:41 EST
>
> From bob-cli-na landing (proposals by bob-cli-na.6 note #1 and bob-cli-na.7 note #1): full bob-plugins npm test measured event-link-times 200-link build at 93.1 ms (na.6) and failed again on bob-plugins 281ee8a and the na.7 change on both apollo and athena; isolated reruns passed (19.7 ms). Not caused by bob-cli-na's record-walk changes.

> **+1** by `bob-cli-ni.land` · 2026-11-19 14:19:55 EST
> **Observed since:** 2026-11-19 14:11:40 EST
>
> bob-cli-ni landing (proposed by bob-cli-ni.5 note #2): full npm test on clean bob-plugins ccc0f72 failed 'perf — one build over a 200-link ledger stays under 25 ms' (scripts/test-ledger-tools-event-link-times.cjs:1069) under parallel load; isolated rerun passed. Unrelated to copy chips.

> **+1** by `bob-cli-nj.2` · 2026-11-19 15:22:34 EST
> **Observed since:** 2026-11-19 14:32:22 EST
>
> Full bob-plugins npm test in this phase failed scripts/test-ledger-tools-event-link-times.cjs:1069 at 148.5 ms vs 25 ms under parallel suite load; isolated clean-base node rerun passed at 20.3 ms. This matches the tracked full-suite-only event-link timing flake.

> **+1** by `bob-cli-nh.6.1.land` · 2026-11-19 17:25:56 EST
> **Observed since:** 2026-11-19 17:20:41 EST
>
> Proposed by bob-cli-nh.6.1.1 note 9 and bob-cli-nh.6.1.2 notes 2/5; landing triage relays their independent full-suite event-link-times 200-link 25ms failures and 3/3 isolated passes. Same node and cold wall-clock root cause; no new failure claimed by lander.
>
> **References:** file:explicit:5366ba3f1c91e381b416eb0b

> **+1** by `bob-cli-no.land` · 2026-11-19 17:43:32 EST
> **Observed since:** 2026-11-19 17:29:15 EST
>
> Proposed by bob-cli-no.3 note #2. Same event-link wall-clock node; current source still uses one hrtime sample. Lander four-file isolated control on c3ca244 passes 55/55; full-suite red is the phase observation. Evidence file:explicit:a98fd800433efd364c6531af.

> **+1** by `bob-cli-nh.7.1.land` · 2026-11-20 08:05:15 EST
> **Observed since:** 2026-11-20 07:59:59 EST
>
> Proposed by bob-cli-nh.7.1.4 note #5: event-link-times 200-link 25ms node fails intermittently in parallel npm test, passes 3/3 alone. Existing km is the same cold wall-clock assertion; consider the proposed serial perf stage with a sound measurement, without weakening the budget. Attributed phase observation; no fresh lander timing-failure claim.

> **+1** by `bob-cli-nu.4.1.4` · 2026-11-20 10:02:17 EST
> **Observed since:** 2026-11-20 09:12:58 EST
>
> Repro 2026-11-20 during bob-plugins conflict repair (rebase of bob-chips Reading-view commit onto 5c41b5b): full 'npm test' failed 'perf — one build over a 200-link ledger stays under 25 ms' twice (220.5 ms, then 184.6 ms; load avg 120-160 on 16 cores). bob-ledger-tools/main.js and the test file were byte-identical to base 5c41b5b; serial 'node --test --test-concurrency=1' rerun passed 40/40 twice.

> **+1** by `1el--code` · 2026-11-20 10:41:17 EST
> **Observed since:** 2026-11-20 09:46:28 EST
>
> Repro 2026-11-20 on bob-plugins 5c41b5b (picker score-first change, ledger-tools untouched): full npm test run alongside cargo test failed 'perf — one build over a 200-link ledger stays under 25 ms'; scripts/test-ledger-tools-event-link-times.cjs passes 3/3 in isolation.

> **+1** by `bob-cli-nu.land` · 2026-11-20 13:47:18 EST
> **Observed since:** 2026-11-20 13:37:45 EST
>
> bob-cli-nu landing triage: phases bob-cli-nu.1 (#2: event-link-times 190.8 ms vs 25 ms, 18.5 ms serial), nu.2--2 (#2: failed in both full-suite runs, unchanged scripts), nu.3 (#3), nu.5, nu.6 (#7) and nu.7 (#2: 117-200 ms under full parallel npm test on apollo, passes alone) all hit the 200-link 25 ms budget in scripts/test-ledger-tools-event-link-times.cjs while touching no ledger-tools code. nu.7 suggests moving these wall-clock budgets to test:perf (concurrency 1).

> **+1** by `fa--code` · 2026-11-20 14:14:58 EST
> **Observed since:** 2026-11-20 13:02:31 EST
>
> Reproduced on apollo: the 'perf — one build over a 200-link ledger stays under 25 ms' test failed in three full bob-plugins npm test runs (an unchanged master 6278b78 worktree and 9b3c339) and passed alone (node --test scripts/test-ledger-tools-event-link-times.cjs: 17/17). Blocks a green npm test gate for unrelated bob-chips work.

> **+1** by `bob-cli-o6.4.1.land` · 2026-11-20 21:16:15 EST
> **Observed since:** 2026-11-20 21:09:59 EST
>
> Proposed by bob-cli-o6.4.1.2 note #1: full npm test failed the event-link 200-link 25ms budget at 45.1ms, unchanged isolated rerun passed at 3.8ms. Same node and wall-clock contention pattern as this task; record title fragments do not change event-link code. Attributed phase evidence; no fresh lander full-suite timing failure.

> **+1** by `bob-cli-oe.land` · 2026-11-20 21:28:02 EST
> **Observed since:** 2026-11-20 21:04:15 EST
>
> bob-cli-oe land review: three bob-cli-oe phases saw test-ledger-tools-event-link-times miss its 25 ms budget under full npm test load on bob-plugins, then pass in isolation with plugins/bob-ledger-tools byte-identical to HEAD: oe.3 39.6 ms (15.8 ms isolated), oe.4 76.2 ms (11.2 ms), oe.5 88.1 ms (7.7 ms).

> **+1** by `bob-cli-oe.8.land` · 2026-11-21 08:33:13 EST
> **Observed since:** 2026-11-21 08:27:15 EST
>
> bob-cli-oe.8 landing: oe.8.2 note #1 reports event-link-times 78ms/25ms in full npm test, isolated clean-base suites pass 40/40; oe.8.3 also reports the same full-suite flake. No ledger timing source/test changed in the jump repair commits. Corroborating this node, no new task.

> **+1** by `bob-cli-om.4` · 2026-11-21 14:20:45 EST
> **Observed since:** 2026-11-21 12:33:55 EST
>
> Reproduced 2026-11-21 in bob-plugins at the rebased 24bc9cc6 (ledger-tools bundle identical to cdd9df70): 'one build over a 200-link ledger stays under 25 ms' took 286ms in full npm test and 95-439ms when run alone with --test-concurrency=1, tracking host load average 137-213 on 16 cores.

> **+1** by `bob-cli-o6.6.1.land` · 2026-11-21 14:54:37 EST
> **Observed since:** 2026-11-21 14:43:11 EST
>
> Proposed by bob-cli-o6.6.1.5 note #4, triaged by the bob-cli-o6.6.1 land agent: on the final integrated bob-plugins tree (cdd9df7 + 240k fix), one full npm test run failed test-ledger-tools-event-link-times.cjs 'one build over a 200-link ledger' at 26.0 ms vs 25 ms under load average ~136; it passed 3/3 alone, and a third full run on the same tree was 8246/0. Evidence file:explicit:282423e57c9f033d6cf61ecc (final2-npm-test*.log).
>
> **References:** file:explicit:282423e57c9f033d6cf61ecc

> **+1** by `bob-cli-oj.5.1.land` · 2026-11-21 16:08:38 EST
> **Observed since:** 2026-11-21 16:00:07 EST
>
> bob-cli-oj.5.1 landing triage: bob-cli-oj.5.1.1 saw scripts/test-ledger-tools-event-link-times.cjs:1069 fail twice under the parallel full npm test (28.5 ms and 33.6 ms vs 25 ms) on bob-plugins 7b44b29+row-kit; the file passed in isolation on the same tree.

> **+1** by `bob-cli-oo.land` · 2026-11-21 16:39:14 EST
> **Observed since:** 2026-11-21 16:10:35 EST
>
> bob-cli-oo landing (proposed by bob-cli-oo.2 #3 and bob-cli-oo.4 #3): full npm test on bob-plugins 604c8a9a + landing edits failed '200-link / 2000-task build stays within the 25 ms budget' (446.8 ms) at load average 134.8; rerun in isolation (node --test scripts/test-ledger-tools-event-link-times.cjs) passes. Unrelated to bank code.

> **+1** by `bob-cli-om.land` · 2026-11-21 16:57:10 EST
> **Observed since:** 2026-11-21 16:24:23 EST
>
> bob-cli-om.land full npm test on bob-plugins ae305a32 + landing edits (2026-11-21 ~21:47Z, apollo load avg ~130): 'perf — one build over a 200-link ledger stays under 25 ms' failed at 306 ms; passed rerun alone (40/40 with frees-marks). Also reported by om.4 #3, om.5 #1, om.6 #3, om.7 #3, om.10 #4.

> **+1** by `bob-cli-o6.land` · 2026-11-21 19:19:21 EST
> **Observed since:** 2026-11-21 18:52:06 EST
>
> bob-cli-o6.1 note #2 (relayed by the bob-cli-o6 land agent): during the title-slot tale gates on athena at load average 124-208, scripts/test-ledger-tools-event-link-times.cjs failed both 25 ms cases ('perf — one build over a 200-link ledger stays under 25 ms' and '200-link / 2000-task build stays within the 25 ms budget') in full npm test, failed the same way on a clean origin/master worktree, and passed in isolation 3 of 3 — load-only, not caused by the title-slot change.

> **+1** by `bob-cli-oj.land` · 2026-11-21 20:50:45 EST
> **Observed since:** 2026-11-21 20:16:47 EST
>
> bob-cli-oj.land 2026-11-21 on athena, bob-plugins 28d76fd plus an unrelated 242e Done-placement fix: event-link-times 'perf — one build over a 200-link ledger stays under 25 ms' failed in full npm test (8540 tests, 3 wall-clock failures) and passed 23/23 run alone. Also proposed by bob-cli-oj.1--1 note #9.

> **+1** by `bob-cli-oz.land` · 2026-11-22 08:19:44 EST
> **Observed since:** 2026-11-22 08:10:28 EST
>
> bob-cli-oz phases (proposed by bob-cli-oz.2--2 note #2, bob-cli-oz.4 note #3, bob-cli-oz.7 note #7): scripts/test-ledger-tools-event-link-times.cjs 25 ms budget failed inside full parallel bob-plugins npm test (36.2 ms phase tree monitor g1zy1a0hhg1m; 90.6 ms clean base monitor gete0w5b2qb4; 82 ms on oz.4 tree) and passed in isolation; bob-ledger-tools untouched by those phases.

> **+1** by `bob-cli-on.11.1.7.2--2` · 2026-11-22 21:30:31 EST
> **Observed since:** 2026-11-22 21:19:55 EST
>
> 2026-11-23 bob-plugins full npm test failed the existing single-sample wall-clock node at 28.1 ms against 25 ms; the same unchanged timing files passed in an isolated serial rerun (event-link-times 3.8 ms; frees-marks 17.9 ms, 40/40 tests). This matches the tracked full-suite load flake. Full-suite failure evidence: file:monitor-retained-log:qh70e1ppjyyr.
>
> **References:** file:monitor-retained-log:qh70e1ppjyyr

> **+1** by `bob-cli-on.11.1.7.2--6` · 2026-11-23 00:08:28 EST
> **Observed since:** 2026-11-23 00:06:16 EST
>
> 2026-11-23 final gate monitor 16hpvrb8fdz2 on the integrated bob-plugins tree: full npm test failed this exact 200-link event-link-times 25 ms node at 47.3 ms; its isolated same-file control passed, measuring 3.7 ms (perf subtest 9.715 ms), and the full 40-test control passed. The only raw plugin-suite failures were the two tracked 25 ms ledger timing nodes; all adjusted plugin gates and bob-cli just check passed.
>
> **References:** file:monitor-retained-log:16hpvrb8fdz2

> **+1** by `bob-cli-pf.4.1.land` · 2026-11-23 03:05:33 EST
> **Observed since:** 2026-11-23 02:52:29 EST
>
> Epic bob-cli-pf.4.1 phases .1/.2/.3/.4/.5/.6 each hit scripts/test-ledger-tools-event-link-times.cjs:1069 in full bob-plugins npm test on apollo (67, 30.9, 108.4, 39.1 ms vs 25 ms; 76.9 ms on a clean pre-phase base) while touching no event-link code; isolated reruns pass (5.6 ms). Proposed in pf.4.1.1 note #1, pf.4.1.3 note #1, pf.4.1.4 note #1.

> **+1** by `bob-cli-pf.4.1.7.land` · 2026-11-23 11:28:02 EST
> **Observed since:** 2026-11-23 11:21:04 EST
>
> Landing triage of bob-cli-pf.4.1.7.4 proposal #6 and pf.4.1.7.3 final acceptance: both phases hit event-link-times under full npm test, with the unchanged affected suites passing 40/40 in isolation. New phase evidence is recorded at file:explicit:8fc60a0e749f3dac06629c1b and file:explicit:f6260a2e647be44fbff28af9. Same existing single-sample wall-clock defect; no new task.
>
> **References:** file:explicit:8fc60a0e749f3dac06629c1b

> **+1** by `bob-cli-pq.land` · 2026-11-23 14:57:51 EST
> **Observed since:** 2026-11-23 14:42:15 EST
>
> bob-cli-pq.3 (note #6, PROPOSED FOLLOW-UP via bob-cli-pq.land): full bob-plugins npm test on b75ed489+pq.3 hit event-link-times 28.4ms >25ms; passed in a serial rerun on the unchanged implementation. pq.3 changed no event-link code.

> **+1** by `bob-cli-pf.5.1.land` · 2026-11-23 20:23:23 EST
> **Observed since:** 2026-11-23 20:08:57 EST
>
> bob-cli-pf.5.1 landing triage: three pf.5.1 phases reproduced it independently in full bob-plugins npm test on property-editor trees that never touch event-link-times: pf.5.1.2 note #2 (95.0ms vs 25ms, passes isolated at 6.4ms), pf.5.1.3 note #1 (351ms/580ms vs 25ms; 15.9ms isolated, 12.9ms on clean HEAD), pf.5.1.4 note #1 (~130ms vs 25ms, 40/40 isolated).

> **+1** by `bob-cli-pf.6.1.land` · 2026-11-24 09:09:24 EST
> **Observed since:** 2026-11-24 09:03:47 EST
>
> Relayed by bob-cli-pf.6.1 land from child PROPOSED FOLLOW-UP notes (pf.6.1.1 #2, pf.6.1.2 #2, pf.6.1.4 #3/#9): scripts/test-ledger-tools-event-link-times.cjs 200-link 25 ms assertion failed under full bob-plugins npm test on apollo at 69 ms (pf.6.1.1), 50-120 ms (pf.6.1.2), 47.8 ms and 34.6 ms (pf.6.1.4, unit 9224/9226), while the unchanged isolated file passes 23/23 and the clean-base controls (e9d202c0, da688dd3) pass that node. Not caused by the frontmatter takeover epic.

> **+1** by `bob-cli-pl.1--4` · 2026-11-24 12:31:49 EST
> **Observed since:** 2026-11-24 11:51:26 EST
>
> Independent reproduction during bob-plugins conflict repair onto 21bbd30c: final npm test unit stage had 9258 pass, 2 timing failures, 5 skip; this exact 200-link node measured 83.2 ms against 25 ms. The serial performance stage passed 26/26. On the unchanged final tree, node --test --test-concurrency=1 scripts/test-ledger-tools-event-link-times.cjs scripts/test-ledger-tools-frees-marks.cjs passed 40/40 and event-link-times reported 5.9 ms. Timing node and production code were unchanged by the repair.

> **+1** by `bob-cli-pl.4.1.land` · 2026-11-24 14:11:30 EST
> **Observed since:** 2026-11-24 14:06:01 EST
>
> Proposed by bob-cli-pl.4.1.1 note #4 and echoed by bob-cli-pl.4.1.3 #3: event-link-times 200-link 25ms assertion failed under the full suite (74.7ms in presentation phase) and passed in isolation on unchanged code. Lander reviewed epic diffs: neither the timing node nor its production implementation changed. Relayed phase evidence, not a new full-suite reproduction.

> **+1** by `bob-cli-px.land` · 2026-11-24 16:36:18 EST
> **Observed since:** 2026-11-24 16:11:44 EST
>
> bob-cli-px.4 (Task Status Cycler Mail Close guard, 2026-11-24, athena) saw scripts/test-ledger-tools-event-link-times.cjs's 200-link 25 ms perf assertion fail under the full bob-plugins npm test. Isolated reruns passed, and the test and implementation were unchanged by that phase (px.4 note #1). Impact: it blocks a green full npm test for unrelated plugin epics.

> **+1** by `bob-cli-pw.land` · 2026-11-25 08:13:56 EST
> **Observed since:** 2026-11-25 07:28:23 EST
>
> Independent report from bob-cli-pw.7 note #1 (2026-11-25, bob-plugins clean base before c1819664), relayed by the bob-cli-pw land agent; not caused by the meeting epic. full npm test: Event Link Times 200-link assertion measured 145.3 ms vs 25 ms; passed in isolation.

> **+1** by `bob-cli-ph.7.1.land` · 2026-11-25 13:13:01 EST
> **Observed since:** 2026-11-25 13:06:31 EST
>
> Triaged proposing bead bob-cli-ph.7.1.4 note #4: full npm test reported event-link-times 200-link build 152.5ms/25ms. Independent unchanged 8254caa4 control: event-link-times, frees-marks and relation-chips suites pass 68/68 together. Same existing single wall-clock sample under full-suite load, no new task.

> **+1** by `bob-cli-ph.land` · 2026-11-26 07:30:01 EST
> **Observed since:** 2026-11-26 06:52:52 EST
>
> Relayed by bob-cli-ph.land from proposing bead bob-cli-ph.2 note #1: full bob-plugins npm test on a73f70bf (2026-11-23) failed test-ledger-tools-event-link-times.cjs:1069 '200-link ledger stays under 25 ms' at 82.4 ms (68.6 ms on clean pre-fix tree); isolated rerun passed 40/40 at 11.8 ms. Not caused by the true-case drawer epic.

## References

- file:monitor-retained-log:kchgevk2nxvh
- file:explicit:5366ba3f1c91e381b416eb0b
- file:explicit:282423e57c9f033d6cf61ecc
- file:monitor-retained-log:qh70e1ppjyyr
- file:monitor-retained-log:16hpvrb8fdz2
- file:explicit:8fc60a0e749f3dac06629c1b

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-km: event-link-times 200-link Live Preview 25 ms wall-clock assertion flakes under full npm test load [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1cd--code][1] | Check current existing trackers and planned conditional closures | 1 |
| read-by | [agent:1f9--code][2] | Compare the same 200-link budget report with this run's failure | 1 |
| read-by | [agent:1gb--2][3] | Check whether the broader link-mark performance flake is the same root cause as this timing failure | 1 |
| read-by | [agent:bob-cli-kr.4.1.land][4] | Recheck follow-up tracker state for kr.4.1 landing triage | 2 |
| read-by | [agent:bob-cli-kx.3.1.land][5] | Check whether observed timing flakes and nav-hotkeys budget are already tracked | 1 |
| read-by | [agent:bob-cli-lc.6][6] | Check existing tracker for the full-suite 200-link wall-clock performance assertion failure | 1 |
| read-by | [agent:bob-cli-lj.4--1][7] | Match clean-base event-link-times 200-link timing failure to existing tracking | 1 |
| read-by | [agent:bob-cli-lm.2][8] | Confirm the existing tracker for the baseline 200-link performance assertion | 1 |
| read-by | [agent:bob-cli-ls.land--2][9] | cite timing flake bead for bank subscription closeout | 1 |
| read-by | [agent:bob-cli-lt.land][10] | Candidate duplicate for bob-cli-lt follow-up triage | 1 |
| read-by | [agent:bob-cli-mf.land][11] | Check status of matching pre-existing failure task | 1 |
| read-by | [agent:bob-cli-mr.1][12] | checking if timing flake covers off-clock-link-chips | 2 |
| read-by | [agent:bob-cli-ms.4][13] | Need status of event-link-times flake bead | 1 |
| read-by | [agent:bob-cli-ms.8.1--1][14] | Check whether this existing bead tracks the full-suite performance budget failures before adding a proposed follow-up | 1 |
| read-by | [agent:bob-cli-ms.land][15] | Check perf-flake task status for ms follow-up triage | 2 |
| read-by | [agent:bob-cli-n7.land--a][16] | Determine current statuses and scope for T5 Landing triage | 4 |
| read-by | [agent:bob-cli-na.land][17] | Check existing timing-flake task for corroboration of na.6/na.7 follow-ups | 1 |
| read-by | [agent:bob-cli-nj.2][18] | Need to confirm the exact event-link-times performance failure tracked by this task. | 1 |
| read-by | [agent:bob-cli-nu.4.1.1][19] | Identify which existing beads track the baseline docs URL and 25ms perf failures to cite in follow-up notes | 1 |
| read-by | [agent:bob-cli-nu.4.1.4][20] | Confirm candidate duplicate for flake/docs-check report from bob-plugins conflict repair | 1 |
| read-by | [agent:bob-cli-nu.4.1.land][21] | Check status of tracker cited by bob-cli-nu.4.1 phase follow-up notes | 1 |
| read-by | [agent:bob-cli-nu.5][22] | Check the ledger perf flake bead tracking the 25 ms budget failure | 1 |
| read-by | [agent:bob-cli-o6.6.1.land][23] | Check existing +1 reporters and notes before corroborating from the o6.6.1 landing | 1 |
| read-by | [agent:bob-cli-oj.7][24] | Identify which existing task beads track the gate failures I hit (timing flake, docs budgets, yaml-done-returns) so I cite them | 2 |
| read-by | [agent:bob-cli-oj.land][25] | Check whether it already tracks a bob-cli-oj follow-up before corroborating | 1 |
| read-by | [agent:bob-cli-on.11.1.7.2--2][26] | Confirm the tracked event-link-times timing flake covers this failed perf assertion | 2 |
| read-by | [agent:bob-cli-on.11.1.7.2--3][26] | Inspect newest timing-flake evidence entries before recording this monitor's result | 2 |
| read-by | [agent:bob-cli-on.11.1.7.2--4][26] | Check whether this task covers either exact 25 ms ledger timing node from the final-gates run. | 2 |
| read-by | [agent:bob-cli-on.11.1.7.2--5][26] | Need the existing event-link timing record to match the failing gate node and append fresh control evidence | 1 |
| read-by | [agent:bob-cli-pf.5.1.2][27] | Cite tracker for event-link-times flake | 1 |
| read-by | [agent:bob-cli-pf.5.1.land][28] | Triage pf.5.1 flaky-test follow-ups against existing tracking beads | 1 |
| read-by | [agent:bob-cli-pf.6.1.4--1][29] | Compare event-link timing failure with known load flake | 1 |
| read-by | [agent:bob-cli-pf.6.1.4--2][29] | Review assigned acceptance criteria and tracked generic test failures | 1 |
| read-by | [agent:bob-cli-pf.6.1.land][30] | Check whether pf.6.1 evidence is already recorded | 2 |
| read-by | [agent:bob-cli-ph.land][31] | Check whether ph.2 #1 event-link 25ms flake is this report | 1 |
| read-by | [agent:bob-cli-pl.1--4][32] | Compare exact timing failures from plugin rebase verification against known flakes | 1 |
| read-by | [agent:bob-cli-pq.land][33] | Check whether pq.3 timing flake proposal duplicates this task | 1 |
| read-by | [agent:bob-cli-pw.7][34] | Confirm the existing tracker and scope for the Event Link Times full-suite timing failure | 2 |
| read-by | [agent:fa--code][35] | Confirm this is the same event-link-times 25 ms flake before corroborating | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1cd.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1f9.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1gb.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kr.4.1.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kx.3.1.land.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-lc.6/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-lj.4.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-lm.2/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ls.land.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-lt.land.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mf.land/README.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mr.1/README.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ms.4/README.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ms.8.1.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ms.land/README.md
[16]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n7.land.md
[17]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-na.land/README.md
[18]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nj.2/README.md
[19]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nu.4.1.1/README.md
[20]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nu.4.1.4/README.md
[21]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nu.4.1.land/README.md
[22]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nu.5/README.md
[23]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-o6.6.1.land/README.md
[24]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-oj.7/README.md
[25]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-oj.land.md
[26]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-on.11.1.7.2.md
[27]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pf.5.1.2/README.md
[28]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pf.5.1.land/README.md
[29]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-pf.6.1.4.md
[30]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pf.6.1.land/README.md
[31]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ph.land/README.md
[32]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-pl.1.md
[33]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pq.land/README.md
[34]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pw.7/README.md
[35]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.fa.md

<!-- sase:referenced-by:end -->
