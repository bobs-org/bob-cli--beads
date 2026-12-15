# Bead: bob-cli-3w — Stage ranker 16 ms perf assertion flakes under parallel npm test load

[Bead Pages](../README.md) / bob-cli-3w

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +36 · **↺ Reopened:** ↺2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-3v.land` · **Size:** small
**Created:** 2026-10-03 12:39:55 EDT

## Previously Closed

> ↺ Closed 2026-11-18T06:41:22Z · done
>
> (none)
>
> Reopened 2026-11-28T14:48:45Z by a +1 from @bob-cli-q5.9.1.land

> ↺ Closed 2026-10-25T12:33:50Z · done
>
> (none)
>
> Reopened 2026-11-13T20:56:28Z by a +1 from @bob-cli-lc.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-f8][1] | Prior navigation ranker benchmark repair is relevant methodology, but this report targets different already-warmed CPU tests |
| related | [bead:bob-cli-lp][2] | Same full-suite parallel-load timing flake family in bob-plugins npm test |
| related | [bead:bob-cli-m1][3] | Distinct dependency stage opening node sharing wall-clock sampling pattern with the per-keystroke ranker flake |
| related | [bead:bob-cli-pg][4] | Related load-sensitive per-keystroke timing assertion; this task tracks the separate taskLinks API p95 node. |

_Plus 36 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-f8/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-lp/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-m1/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-pg/README.md

<!-- sase:links:end -->

## Description

Repo: bob-plugins (linked), master 9c271e1. The test's own body was last changed in da7cce4.

- `npm test` failed in 2 of 2 full-suite runs during the bob-cli-3v landing. One measured 16.17 ms with `cargo test` running at the same time. The other measured 28.57 ms with the host at load average ~8.9 on 16 cores. Everything else passed (1575/1576).
- `node --test scripts/test-navigation-dependencies-stage.cjs` passed on its own (10.34 ms, 62/62).
- bob-cli-3v.2 saw the same thing earlier: 16.03 ms in the full suite, 6 ms on its own, in a file it did not touch. bob-cli-3v.5 and bob-cli-3v.6 later got green full-suite runs.

Root cause: the test times one cold `dependencyStageRank(pool, "synthetic cash")` call with `process.hrtime` and asserts it is under 16 ms. `node --test` runs the test files in parallel, so JIT warm-up and CPU contention from other files and other agents decide the result. The ranker code itself is not the cause. Fix idea: warm the ranker up first, then take the min or median of several runs. Or move the timing budget behind an opt-in perf env var so normal `npm test` checks only correctness.

---

\## Flake report

- **Test:** `scripts/test-navigation-dependencies-stage.cjs::stage-ranker-filters-1000-synthetic-tasks-under-16-ms-per-keystroke`
- **Repro:** `npm test (in bob-plugins, under host load); passes with node --test scripts/test-navigation-dependencies-stage.cjs`

Repo: bob-plugins (linked), master 9c271e1. The test's own body was last changed in da7cce4.

- `npm test` failed in 2 of 2 full-suite runs during the bob-cli-3v landing. One measured 16.17 ms with `cargo test` running at the same time. The other measured 28.57 ms with the host at load average ~8.9 on 16 cores. Everything else passed (1575/1576).
- `node --test scripts/test-navigation-dependencies-stage.cjs` passed on its own (10.34 ms, 62/62).
- bob-cli-3v.2 saw the same thing earlier: 16.03 ms in the full suite, 6 ms on its own, in a file it did not touch. bob-cli-3v.5 and bob-cli-3v.6 later got green full-suite runs.

Root cause: the test times one cold `dependencyStageRank(pool, "synthetic cash")` call with `process.hrtime` and asserts it is under 16 ms. `node --test` runs the test files in parallel, so JIT warm-up and CPU contention from other files and other agents decide the result. The ranker code itself is not the cause. Fix idea: warm the ranker up first, then take the min or median of several runs. Or move the timing budget behind an opt-in perf env var so normal `npm test` checks only correctness.

## Notes

[2026-10-20T14:06:14Z · bob-cli-a1.land] Follow-up to the bob-cli-a1 landing reproduction: node --test scripts/test-navigation-dependencies-stage-entry-and-view.cjs passed 23/23 on the same unchanged 049f466 tree after the full-suite timing miss. npm run validate and npm run docs:check also passed.

[2026-10-25T12:33:50Z · bob-cli-an.6.6.6.5.6.5.5.land] Verified by batch-8 lander (bob-cli-an.6.6.6.5.6.5.5.land). bob-plugins ab71502 (phase .4) warms dependencyStageRank 3x, then asserts the minimum of 7 timed runs against the unchanged 16 ms budget in scripts/test-navigation-dependencies-stage-entry-and-view.cjs (the file the original stage.cjs test now lives in). The failure message lists every sample. Perf coverage stays in normal npm test. Phase probe: warmed min ~1.5 ms; a +25 ms/call slowdown fails every sample. Lander reran the full npm test twice at load average 13-15 with a concurrent cargo build: 3648/3648 passed both times, including 'stage ranker filters 1,000 synthetic tasks under 16 ms per keystroke'. Test-only change, so no plugin sync is needed.

[2026-11-18T06:41:22Z · bob-cli-n5.land] Fixed by bob-cli-n5.5 (bob-plugins 87c7b72, test-only): the 1,000-task/16 ms stage-ranker gate in scripts/test-navigation-dependencies-stage-entry-and-view.cjs now asserts on min CPU work over 7 warmed runs (process.threadCpuUsage when available, else process.cpuUsage, the task-wikilink-index-perf-support.cjs convention), keeping wall samples, clock source and host load as failure diagnostics; budget, workload and correctness assertions unchanged. New seam test 'ranker cpu clock charges cpu work, not descheduling' proves a 50 ms Atomics.wait park charges <16 ms CPU while a real CPU spin crosses the budget. n5.5 evidence: file 27/27 x3 standalone; full npm test 7301/7305 with both ranker tests passing at loadavg ~27-37 (two misses were unrelated nodes, triaged to bob-cli-ki and bob-cli-m1). Lander reran the file standalone on bob-plugins master at loadavg 25.6/39.0/39.9 (node v22.14, process.cpuUsage clock): 27/27 pass.

## +1 Evidence

> **+1** by `bob-cli-46.land` · 2026-10-04 09:46:01 EDT
> **Observed since:** 2026-10-04 09:37:17 EDT
>
> Proposed by bob-cli-46.4 note #1: stage-ranker 16 ms assertion failed twice in full npm test runs (19.75 ms and 29.20 ms), then its isolated run passed. Its changes only migrated caller comments and a notice. Land audit confirms the timing test and classifier were untouched by the canonical-name commit 0e6620a; this is the same pre-existing load-sensitive timing assertion, not a failure caused by bob-cli-46. No fresh timing failure run claimed by this lander.

> **+1** by `bob-cli-47.land` · 2026-10-04 10:16:45 EDT
> **Observed since:** 2026-10-04 10:10:19 EDT
>
> Independent reports from epic bob-cli-47 (bob-plugins source split): bob-cli-47.1 saw the clean base c3349aa fail twice at scripts/test-navigation-dependencies-stage.cjs:1051 (20.41 ms, 16.45 ms vs 16 ms); bob-cli-47.2 saw 20.45 ms once in a post-split full suite (11.87 ms isolated); bob-cli-47.3 saw 18.23/26.93 ms and 26.70/35.06 ms in full-suite runs while isolated reruns passed (7.48 ms). Same cold single-call hrtime assertion under parallel node --test load; the split did not touch the test or the ranker. The bob-cli-47 land run's full npm test passed 1764/1764.

> **+1** by `bob-cli-48.land` · 2026-10-04 11:43:10 EDT
> **Observed since:** 2026-10-04 11:32:29 EDT
>
> Proposed by bob-cli-48.2 (note #1), bob-cli-48.4 (note #1), and bob-cli-48.5 (note #1): scripts/test-navigation-dependencies-stage.cjs stage-ranker 16 ms budget failed in full npm test at 29.98 ms, 20.81/26.68 ms, and 19.43 ms, while isolated runs passed (14.48 ms, 9.66 ms). None of those phases touched the ranker or the test (cycler API v2, ledger checklist tiers, nav PRE/POST walk). The bob-cli-48 land run's full npm test on bob-plugins 252ec0e passed 1792/1792, which fits a load-dependent flake.

> **+1** by `bob-cli-4f.land` · 2026-10-04 23:08:20 EDT
> **Observed since:** 2026-10-04 23:02:51 EDT
>
> Proposed by bob-cli-4f.2 note #1: first full npm test after the block-id-prompt test split failed the unchanged stage-ranker assertion at 16.62 ms; isolated navigation suite passed 61/61 on both the split tree and clean base 03f0c17, clean-base npm test passed 1809/1809, and retry on the split tree passed 1809/1809. Landing independently verified b662018 preserves all 61 navigation callback bodies/options byte-for-byte; this land run npm test passed 1809/1809 and the ranker file passed standalone. The split moved the timing test to scripts/test-navigation-dependencies-stage-entry-and-view.cjs; no new timing failure is claimed by this lander. Same cold-call/load-sensitive assertion; no duplicate task.

> **+1** by `bob-cli-4l.land` · 2026-10-06 08:19:48 EDT
> **Observed since:** 2026-10-06 08:12:45 EDT
>
> bob-cli-4l landing (bob-plugins 5d0a200, epic HEAD): full npm test failed only 'stage ranker filters 1,000 synthetic tasks under 16 ms' (scripts/test-navigation-dependencies-stage-entry-and-view.cjs:274) at 17-21 ms under full-suite load; the same test passed 3/3 run alone on the unchanged tree. Epic bob-cli-4l did not touch the ranker or this test.

> **+1** by `bob-cli-5k.land` · 2026-10-07 21:31:17 EDT
> **Observed since:** 2026-10-07 20:47:15 EDT
>
> Independent recurrence during the bob-cli-5k landing on athena, 2026-10-07 ~21:20 EDT, linked bob-plugins at origin/master 2fb3770: full 'npm test' gave 2179/2180 passing. The only failure was 'stage ranker filters 1,000 synthetic tasks under 16 ms per keystroke' (scripts/test-navigation-dependencies-stage-entry-and-view.cjs:260): 'filtering 1,000 tasks took 32.79 ms (budget 16 ms)', with host load average ~82 while cargo test ran in parallel. The walk-identity and other correctness tests all passed. Same cold single-sample timing cause; no code change by bob-cli-5k touched bob-plugins JS.

> **+1** by `bob-cli-5w.land` · 2026-10-09 15:50:54 EDT
> **Observed since:** 2026-10-09 15:42:31 EDT
>
> Relayed independent recurrence from bob-cli-5w.8 note #5 and .10 note #3: full npm suite fails the 1000-task/16ms stage-ranker assertion while isolated runs pass (5w.8: 14/14 three times). Audited successor commits do not alter the ranker or timing assertion. Existing cold-call/load-sensitive flake; no fresh failure claimed by lander.

> **+1** by `bob-cli-6l.5.1.land` · 2026-10-11 16:41:17 EDT
> **Observed since:** 2026-10-11 16:24:45 EDT
>
> Additional sighting during bob-cli-6l.5.1.2, proposed in that phase note: full bob-plugins npm test hit the stage-ranker 16 ms assertion, and an isolated retry of the same test passed at 14.47 ms. The land agent did not re-run the full suite. Same parallel-load timing flake as this task; the Stats phases did not change the ranker.

> **+1** by `bob-cli-6u.land` · 2026-10-12 18:00:47 EDT
> **Observed since:** 2026-10-12 17:22:28 EDT
>
> Proposed by bob-cli-6u.12 note #6 (2026-10-12): stage-ranker 16 ms assertion failed at 44.7 ms under full npm test load and passed alone; bob-cli-6u.10/6u.11 also hit it once each. The 6u phases did not touch the ranker. Triaged by bob-cli-6u.land.

> **+1** by `bob-cli-6u.18.land` · 2026-10-12 20:24:09 EDT
> **Observed since:** 2026-10-12 20:01:23 EDT
>
> Reproduced by bob-cli-6u.18 land agent: bob-plugins master a7fafed full npm test failed 'stage ranker filters 1,000 synthetic tasks under 16 ms per keystroke' (21.0 ms). Re-proposed by phase bob-cli-6u.18.5.

> **+1** by `bob-cli-7c.land` · 2026-10-13 17:30:38 EDT
> **Observed since:** 2026-10-13 17:12:50 EDT
>
> Proposed by bob-cli-7c.5 (note #1), relayed by the bob-cli-7c land agent: during bob-cli-7c.5 on 2026-10-13 the stage-entry 1000-task 16 ms budget measured 30 ms under full-suite npm test load in bob-plugins, then passed 10/10 in isolation on the same tree. It passed in the land agent's full npm test run on 8406ebb plus the cycler fix (18.7 s wall).

> **+1** by `7k` · 2026-10-14 07:19:33 EDT
> **Observed since:** 2026-10-14 07:08:08 EDT
>
> Counted task toggle verification on bob-plugins 0833789: full npm test failed the 1000-task ranker budget at 47.28 ms; an immediate unchanged rerun of test-navigation-dependencies-stage-entry-and-view.cjs passed (12.19 ms total test duration). Ranker source and test were untouched.
>
> **References:** file:explicit:9d8a34837f6498f5ee81a4e8

> **+1** by `bob-cli-7x.land` · 2026-10-15 19:15:55 EDT
> **Observed since:** 2026-10-15 18:51:21 EDT
>
> bob-cli-7x land: stage-ranker 16 ms assertion in test-navigation-dependencies-stage-entry-and-view.cjs took 21.6 ms at bob-plugins 13dbb3d and 19.7 ms at 13dbb3d^ under full npm test load.

> **+1** by `bob-cli-8g.land` · 2026-10-16 16:33:11 EDT
> **Observed since:** 2026-10-16 16:03:37 EDT
>
> bob-cli-8g.land: bob-cli-8g.8 saw the stage-ranker 16 ms assertion fail under full parallel npm test while the isolated ranker test passed, and bob-cli-8g.9 saw it again intermittently on bob-plugins master. The landing run at 5bc2d9d did not hit it. Still blocks a reliably green npm test.

> **+1** by `bob-cli-8w.land` · 2026-10-17 17:59:54 EDT
> **Observed since:** 2026-10-17 17:40:07 EDT
>
> bob-cli-8w landing (proposed by bob-cli-8w.2 PROPOSED FOLLOW-UP #1): full npm test at bob-plugins 3e359a6 failed the stage-ranker 16 ms assertion (33.04 ms) under parallel load; the land review's second full run failed it again, and it passes when run alone. bob-cli-8w did not touch the stage ranker.

> **+1** by `bob-cli-99.land` · 2026-10-18 16:02:49 EDT
> **Observed since:** 2026-10-18 15:54:53 EDT
>
> bob-cli-99 landing, proposed by 99.2 note 2 and confirmed again by 99.3/99.4: full npm test on clean bob-plugins 74e3d9b failed the 1000-task ranker budget (34.4 ms test duration); node --test scripts/test-navigation-dependencies-stage-entry-and-view.cjs immediately passed 23/23 on the unchanged tree. Existing timing flake, not Reading Board work.

> **+1** by `bob-cli-9k.land` · 2026-10-18 20:14:49 EDT
> **Observed since:** 2026-10-18 19:47:53 EDT
>
> bob-cli-9k.land relaying bob-cli-9k.5 note 1: during the ledger-chips phase's full bob-plugins npm test (base 60148ab plus the homes chips), the stage ranker 16 ms perf assertion missed once at 16.01 ms and passed unchanged on rerun at 10.83 ms; a later full run during this landing (bob-plugins fdc4528, 3104 tests) did not flake. Same symptom and root cause as this task (timing budget under parallel load).

> **+1** by `bob-cli-a0.10.1.land` · 2026-10-20 01:20:44 EDT
> **Observed since:** 2026-10-20 00:55:47 EDT
>
> Corroborated by epic bob-cli-a0.10.1 phases .3/.4/.5: stage-ranker-filters-1000-synthetic-tasks-under-16-ms-per-keystroke missed at 23ms and 17.87ms under the full npm test suite on docs-only trees, passed in isolation (14/14) and at 16.755ms on clean base 7e74901.

> **+1** by `bob-cli-a0.10.1.land--1` · 2026-10-20 02:17:57 EDT
> **Observed since:** 2026-10-20 01:41:41 EDT
>
> Full npm test during docs-only verification again measured the 1,000-task stage-ranker at 17.66 ms against 16 ms. This is another full-suite timing miss; no isolated rerun was made.

> **+1** by `bob-cli-a1.land` · 2026-10-20 10:03:23 EDT
> **Observed since:** 2026-10-20 09:52:01 EDT
>
> bob-cli-a1 land, consolidating a1.1 note #2 and a1.2 note #2: full npm test on unchanged bob-plugins 049f466 independently missed the 1000-task/16ms stage-ranker assertion (32.475863ms total test duration). Epic commits leave the ranker and timing test unchanged. The phases reported clean-base failures and unchanged isolated passes. Full-suite log attached; no new task.
>
> **References:** file:explicit:c8d89bc75d79562000f004b3

> **+1** by `bob-cli-a2.land` · 2026-10-20 13:54:03 EDT
> **Observed since:** 2026-10-20 13:19:46 EDT
>
> bob-cli-a2.land repro: full 'npm test' on bob-plugins master b61f214 failed 'stage ranker filters 1,000 synthetic tasks under 16 ms per keystroke' (filtering took 21.04 ms, budget 16 ms; run right after a parallel cargo just check); 'node --test scripts/test-navigation-dependencies-stage-entry-and-view.cjs' alone passed 3/3. Not caused by the relation epic (dependency-stage ranker code).

> **+1** by `bob-cli-ak.land` · 2026-10-21 10:36:48 EDT
> **Observed since:** 2026-10-21 10:26:32 EDT
>
> bob-cli-ak landing, proposing beads ak.1 note 1 and ak.3 note 1: independent full npm test on unchanged bob-plugins 3e014b9 missed the stage-ranker 16ms budget at 16.92ms. Immediate isolated node --test scripts/test-navigation-dependencies-stage-entry-and-view.cjs passed 23/23 on the same tree. Existing load-sensitive flake, not recurrence epic work.
>
> **References:** file:explicit:d5d1a0b22b67564637f53139

> **+1** by `bob-cli-as.land` · 2026-10-23 11:36:02 EDT
> **Observed since:** 2026-10-23 11:18:21 EDT
>
> bob-cli-as.4 and bob-cli-as.6 (proposing beads) saw the stage-ranker 16 ms assertion fail in full npm test runs at 16.60 ms and 20.53 ms (clean HEAD 973acea for the latter) while the isolated perf suite passed; the bob-cli-as land agent's full run at f5557ec passed it, consistent with a load-dependent flake.

> **+1** by `bob-cli-bp.land` · 2026-10-24 19:01:13 EDT
> **Observed since:** 2026-10-24 18:35:08 EDT
>
> Proposed by bob-cli-bp.2 note #3, bob-cli-bp.3 notes #2-#3, bob-cli-bp.4 note #3, and bob-cli-bp.5 note #4 (Day strip epic): the unchanged stage-ranker 1,000-task <16 ms assertion at scripts/test-navigation-dependencies-stage-entry-and-view.cjs:510 missed in full npm test runs at 24-44 ms, 16.99 ms (clean base), 23.26 ms, 21.59 ms, 16.88 ms, and 19.98 ms, while isolated runs passed (11 ms, 23/23 twice) and an immediate full-suite rerun passed 3,647/3,647. None of those phases touched the navigation ranker or the test (bob-ledger-tools stats/Day strip fragments only). The bob-cli-bp land run's full npm test passed 3648/3648; no fresh timing failure claimed by this lander.

> **+1** by `bob-cli-bj.land` · 2026-10-24 19:57:44 EDT
> **Observed since:** 2026-10-24 19:37:02 EDT
>
> Proposed by bob-cli-bj.8 note #2 (relayed by bob-cli-bj.land): the stage-ranker 16 ms assertion failed in bj.8's full npm test (20.83 ms) and passed on isolated retry (16.07 ms); bj.8 changed neither the ranker nor the test. The bj.land full npm test on bob-plugins 21e9923 passed 3648/3648, consistent with a load-sensitive flake.

> **+1** by `bob-cli-lc.land` · 2026-11-13 15:56:28 EST
> **Observed since:** 2026-11-13 15:26:42 EST
>
> Proposed by bob-cli-lc.7 (note #3): npm test stage-ranker 'filters 1,000 synthetic tasks under 16 ms' failed under full-suite load on 2026-11-13 (bob-plugins after 0b1000b, before b2a77a7), isolated rerun passed — the flake recurs after the 2026-10-25 close.

> **+1** by `bob-cli-ln.land` · 2026-11-15 07:14:49 EST
> **Observed since:** 2026-11-15 06:38:33 EST
>
> bob-cli-ln landing (bob-cli-ln.land), relaying PROPOSED FOLLOW-UP bob-cli-ln.6 note #2: full bob-plugins npm test on 3a41a3e (2026-11-15) failed the navigation-dependencies-stage ranker budget at 16.12 ms vs 16 ms under parallel load; passes in isolation. Not caused by the Areas card epic.

> **+1** by `bob-cli-m0.land` · 2026-11-16 09:32:53 EST
> **Observed since:** 2026-11-16 09:16:27 EST
>
> bob-cli-m0.3 note #1 (PROPOSED FOLLOW-UP, 2026-11-16): navigation stage-ranker 16 ms budget failed in a clean-base full npm test run on bob-plugins (post-4678586); relayed by the bob-cli-m0 land agent.

> **+1** by `bob-cli-mc.land` · 2026-11-16 14:48:36 EST
> **Observed since:** 2026-11-16 14:09:05 EST
>
> bob-plugins cf25d60 + bob-cli-mc land edits, full npm test on apollo 2026-11-16 (14 fails): stage ranker 1,000-task 16 ms per-keystroke budget failed (438 ms) in the full run; the file passed 26/26 twice in isolation.

> **+1** by `bob-cli-mf.land` · 2026-11-17 04:52:26 EST
> **Observed since:** 2026-11-17 04:27:25 EST
>
> bob-cli-mf.land full bob-plugins npm test on master 9ae8142 (2026-11-17): dependencies-stage-entry-and-view.cjs:510 best-of-7 16.09 ms vs 16 ms budget in the first full run; passed in isolation (2/2) and in a second full run.

> **+1** by `bob-cli-mu.land` · 2026-11-17 17:00:31 EST
> **Observed since:** 2026-11-17 16:52:16 EST
>
> Proposed by bob-cli-mu.1 note #3; triaged by bob-cli-mu.land. Phase reports dependencies-stage-entry-and-view timing-budget failure only under full-suite load, passing isolated on both trees. This maps to the stage-ranker node here, not the distinct stage-performance growth-ratio task bob-cli-m1. No new lander timing failure claimed.

> **+1** by `bob-cli-q5.9.1.land` · 2026-11-28 09:48:45 EST
> **Observed since:** 2026-11-28 09:29:43 EST
>
> Regression of the bob-cli-n5.5 fix (bob-plugins 87c7b72), relayed by bob-cli-q5.9.1.land from bob-cli-q5.9.1.3 note #2: on 2026-11-27 ~21:20 EST, a full parallel npm test in bob-plugins (HEAD 145b4a3d plus the q5.9.1.3 snooze planner change, which does not touch the ranker) failed only scripts/test-navigation-dependencies-stage-entry-and-view.cjs 'ranker cpu clock charges cpu work, not descheduling': the 50 ms parked Atomics.wait sleep was charged 24.09 ms CPU against the 16 ms budget. It then passed twice in isolation. 10454 pass / 1 fail / 4 skip, perf 28/28. The seam test added by the fix is itself load-sensitive, likely because process.cpuUsage counts CPU on other threads when threadCpuUsage is unavailable. The 'stage ranker filters 1,000 synthetic tasks' gate passed in that run. bob-cli-q5.9.1.land's own full npm test on bob-plugins d3e748a6 on 2026-11-28 09:40 EST passed both ranker tests.

> **+1** by `bob-cli-s9.16.1.land` · 2026-12-01 23:59:49 EST
> **Observed since:** 2026-12-01 23:49:24 EST
>
> bob-cli-s9.16.1.5 (freshness phase, note #1) saw the full npm test fail once in scripts/test-navigation-dependencies-stage-entry-and-view.cjs 'ranker cpu clock charges cpu work, not descheduling' (50 ms parked sleep charged 21.44 ms CPU vs a 16 ms budget) on bob-plugins at 4e45d0c5 under load; the isolated rerun passed 28/28 and the phase did not touch the ranker. Relayed by the bob-cli-s9.16.1 land agent.

> **+1** by `bob-cli-s9.15.1.8.1.land` · 2026-12-02 18:55:08 EST
> **Observed since:** 2026-12-02 17:54:58 EST
>
> Independent bob-plugins verification on 2026-12-02, Node v20.19.2: npm test failed the stage-ranker parked-sleep CPU node in 2 of 3 full-suite runs (17.89 ms and 27.21 ms CPU versus the 16 ms limit); an isolated single-file rerun passed 28/28. Neither the ranker nor its test file changed. The serial performance stage passed 44/44 in all runs. Evidence records the runs and the separate viewport timing flake.
>
> **References:** file:explicit:83db0e597827cefce81a1721

> **+1** by `bob-cli-uc.2.1.land` · 2026-12-04 09:42:25 EST
> **Observed since:** 2026-12-04 09:37:25 EST
>
> Corroborating PROPOSED FOLLOW-UP from bob-cli-uc.2.1.2 note #2: on the combined plugin tree (00a5cde plus local-mounts), full npm test at host load about 16 failed ranker cpu clock charges cpu work, not descheduling (scripts/test-navigation-dependencies-stage-entry-and-view.cjs:629); a 50 ms park charged 31.92 ms CPU against a 16 ms budget. The phase reran the unchanged file successfully 3/3 and clean base 2/2, then the full gate passed. This is that phase reproduction, not a new lander reproduction. No new task; Track Card code did not change the ranker.

> **+1** by `bob-cli-v5.land` · 2026-12-06 22:03:00 EST
> **Observed since:** 2026-12-06 21:42:03 EST
>
> Proposed by bob-cli-v5.7 #4 (triaged by bob-cli-v5 land agent): scripts/test-navigation-dependencies-stage-entry-and-view.cjs ranker CPU-clock assertion failed during the v5.7 full npm test on bob-plugins around 88a99c7a — a 50 ms parked sleep was charged over the 16 ms CPU budget under host load; the file was not touched by the phase. My full 'npm run test:unit' rerun on bob-plugins master ee433e98 (2026-12-07) passed this node, consistent with a load-only flake.

## References

- file:explicit:9d8a34837f6498f5ee81a4e8
- file:explicit:fcf6e006c27bd0600d8b345a
- file:explicit:c8d89bc75d79562000f004b3
- file:explicit:d5d1a0b22b67564637f53139
- file:explicit:83db0e597827cefce81a1721

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-3w: Stage ranker 16 ms perf assertion flakes under parallel npm test load [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1cv--1][1] | Inspect exact scope and prior evidence for unrelated check failures | 2 |
| read-by | [agent:7k][2] | Confirm matching baseline test failures and check whether existing reports accept corroboration | 1 |
| read-by | [agent:bob-cli-47.land][3] | Need the candidate flake report to decide whether to +1 | 1 |
| read-by | [agent:bob-cli-48.land][4] | Corroborate stage-ranker timing flake reported by bob-cli-48 phases | 1 |
| read-by | [agent:bob-cli-4f.land][5] | Need to triage bob-cli-4f.2 timing flake proposal against its existing task | 1 |
| read-by | [agent:bob-cli-6l.1][6] | Check whether a clean-base plugin test failure is already tracked | 2 |
| read-by | [agent:bob-cli-6l.5.1.2][7] | Need the existing bead that tracks the stage ranker timing failure | 1 |
| read-by | [agent:bob-cli-6l.5.1.land][8] | Need status and scope to triage Stats landing follow-ups | 1 |
| read-by | [agent:bob-cli-6u.10][9] | Identify the existing task tracking the stage-ranker timing flake before recording the phase follow-up | 2 |
| read-by | [agent:bob-cli-78.5][10] | Cite tracking bead for ranker timing flake | 1 |
| read-by | [agent:bob-cli-7c.land][11] | Check whether the nav stage ranker perf flake matches the 7c.5 stage-entry 1000-task flake | 1 |
| read-by | [agent:bob-cli-8w.2--1][12] | Check whether the full-suite ranker timing outlier is already tracked | 1 |
| read-by | [agent:bob-cli-a0.10.1.2][13] | Check whether a clean-base plugin test failure already has a tracked task | 1 |
| read-by | [agent:bob-cli-a0.10.1.land--1][14] | Compare the observed stage-ranker timing failure with its existing flakiness report | 1 |
| read-by | [agent:bob-cli-ak.1--1][15] | Check whether unrelated full-suite failures already have tracking beads before recording phase follow-ups | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.4][16] | Need task defect detail | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.4][17] | need batch8 perf lesson context | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.land][18] | Land epic bob-cli-an.6.6.6.5.6.5.5: verify 3w scope covers the fixed test | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.land][19] | Scope batch-8 flake phases for the successor epic | 1 |
| read-by | [agent:bob-cli-an.6.land][20] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-as.6][21] | Confirm the existing task for the stage-ranker performance assertion reproduced on clean base | 1 |
| read-by | [agent:bob-cli-bj.8][22] | Need confirm whether the existing performance assertion bead covers the npm test failure before citing it in this phase's follow-up note. | 1 |
| read-by | [agent:bob-cli-bp.land][23] | Check whether stage-ranker perf flake follow-up from bob-cli-bp children duplicates this | 1 |
| read-by | [agent:bob-cli-k7.land][24] | Check whether block-id-prompt timing flake is a duplicate | 1 |
| read-by | [agent:bob-cli-lj.4--1][25] | Match clean-base stage ranker 16 ms assertion to existing tracking | 1 |
| read-by | [agent:bob-cli-mf.land][26] | Check status of matching pre-existing failure task | 1 |
| read-by | [agent:bob-cli-mr.1][27] | checking if timing flake covers off-clock-link-chips | 2 |
| read-by | [agent:bob-cli-my.land][28] | Compare the highest-corroborated landing-blocking flake against lower-priority backlog candidates | 1 |
| read-by | [agent:bob-cli-n5.5][29] | Need ranker-measurement task scope and triage notes | 2 |
| read-by | [agent:bob-cli-n5.land][30] | Need task scope and notes to verify the epic resolved it | 1 |
| read-by | [agent:bob-cli-nj.2][31] | Need to compare its full-suite performance assertion failure with the current plugin test run. | 1 |
| read-by | [agent:bob-cli-q5.9.1.land][32] | Need the candidate report for q5.9.1 follow-up triage | 4 |
| read-by | [agent:bob-cli-qi.land--g][33] | Compare existing stage-ranker timing flake with the observed cold index-build threshold failure | 1 |
| read-by | [agent:bob-cli-s9.16.1.5][34] | Cite existing flake bead for ranker cpu clock PROPOSED FOLLOW-UP | 1 |
| read-by | [agent:research.0e.cdx][35] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][36] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1cv.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.7k/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-47.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-48.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-4f.land/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-6l.1/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-6l.5.1.2/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-6l.5.1.land/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-6u.10/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-78.5/README.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-7c.land/README.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-8w.2.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-a0.10.1.2/README.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-a0.10.1.land.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ak.1.md
[16]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.4/README.md
[17]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.4/README.md
[18]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.land.md
[19]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.land.md
[20]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[21]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-as.6/README.md
[22]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-bj.8/README.md
[23]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-bp.land/README.md
[24]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-k7.land/README.md
[25]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-lj.4.md
[26]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mf.land/README.md
[27]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mr.1/README.md
[28]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-my.land.md
[29]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-n5.5/README.md
[30]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n5.land.md
[31]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nj.2/README.md
[32]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-q5.9.1.land/README.md
[33]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-qi.land.md
[34]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.16.1.5/README.md
[35]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[36]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md

<!-- sase:referenced-by:end -->
