# Bead: bob-cli-f8 — Task-wikilink snapshot and ranking CPU budgets fail repeatedly on athena

[Bead Pages](../README.md) / bob-cli-f8

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +22 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-f5.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-f5.land.md) · **Size:** large
**Created:** 2026-11-01 11:41:35 EST · **Closed:** 2026-11-27 15:11:01 EST

## Previously Closed

> ↺ Closed 2026-11-12T00:52:01Z · done
>
> (none)
>
> Reopened 2026-11-16T01:36:55Z by a +1 from @1cv--1

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-3w][1] | Prior navigation ranker benchmark repair is relevant methodology, but this report targets different already-warmed CPU tests |
| related | [bead:bob-cli-io][2] | Related plugin performance-test investigation; f8 has CPU-timed ranking/snapshot failures and a secondary observation of this distinct frees-mark wall-clock node |
| related | [bead:bob-cli-kn][3] | Sibling cold-build observation recorded on f8; kj.6 showed the tail is independent of the f8 snapshot/rank cause |
| related | file:explicit:1e174e03afca3ba6c01d2d2f | attached via sase artifact create --bead |
| related | file:explicit:3d550e65cc62b734faea3798 | attached via sase artifact create --bead |

_Plus 30 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-3w/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-io/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-kn/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-f5.3 #1 (warm snapshot and ranking) and bob-cli-f5.4 #1 (ranking); triaged by bob-cli-f5.land.

Clean bob-plugins 32c9e03248a03c1570f4dea6a29e7c8f6c15f130 on athena, Node v22.14.0, fails two nodes in scripts/test-block-id-prompt-task-wikilink-index-performance.cjs in three unchanged runs: one combined focused run and two isolated node --test runs. Warm snapshot plus order measured 75.7, 82.9, 80.8 ms against 50 ms; one keystroke rank of 5,000 rows measured 12.5, 12.2, 12.9 ms against 12 ms. Phase f5.3 reported identical failures on its clean base as well. These two gates are currently repeatable in isolation, so this is filed as ci, not assumed to be a load-only flake.

The same file also had an intermittent cold-build chunk miss in the third run (16.4 > 16 ms); it passed the first two. Keep that observation with this performance investigation, without claiming the same root cause is proved.

Investigate and repair the TaskWikilinkIndex snapshot/order performance contract or its measurement. The tests ALREADY measure CPU time, warm the rank path, and take best-of 5/7 samples. Do not misdiagnose this as wall-clock scheduling or blindly increase budgets. Inspect the production snapshot/rank path, establish reproducible Node/host measurements, and preserve a test that detects real slowdowns. The performance test and block-id-prompt production code were untouched by f5. Test history: 4ef761a introduced the index coverage; f0c1c97 is its latest repair. No active epic in the current list causally owns this defect (eq is already closed).

This is distinct from closed bob-cli-3w: that task fixed cold process.hrtime measurement of navigation dependencyStageRank for 1,000 rows / 16 ms, a different ranker and file. Same-type/all-type searches and last-week sweeps found no task for the current CPU budgets. Size large because the underlying cost/measurement cause is not yet established and needs planning; do not silently redefine the production latency target.

Repro: node --test scripts/test-block-id-prompt-task-wikilink-index-performance.cjs
Evidence: file:explicit:3f28f3367c36f04929e7f6a0, file:explicit:e2d6e77a67e959ecb6b61bdb, file:explicit:59db89a083d8355365b792e0.

---

\## CI failure

- **Node:** `scripts/test-block-id-prompt-task-wikilink-index-performance.cjs::warm snapshot plus order takes at most 50 ms; scripts/test-block-id-prompt-task-wikilink-index-performance.cjs::one keystroke rank of 5,000 rows takes at most 12 ms`

Both nodes failed in all three unchanged-tree runs, one combined and two standalone: snapshot 75.7/82.9/80.8 ms versus 50 ms; rank 12.5/12.2/12.9 ms versus 12 ms. Already CPU-timed, warmed, and best-of sampled. Cause not established; no passing rerun claimed.

## Notes

[2026-11-01T22:57:54Z · bob-cli-fd.land] bob-cli-fd landing disposition of fd.2 note #1: its additional wikilink performance failure is already covered here. On apollo at bob-plugins 7dbbb6d, the isolated scripts/test-block-id-prompt-task-wikilink-index-performance.cjs run passed all 5 tests today. No new independent failure or +1 claimed, and no duplicate task created; the original athena CPU evidence remains valid.

[2026-11-10T00:33:19Z · bob-cli-je.land] Fresh landing control on bob-plugins f06c7e8 (2026-11-09): node --test over index-performance, freshness-mark-surfaces, and task-link-marks-live gives 59/62 pass. The three failures are index cold chunk 16.1ms >16ms, warm snapshot/order 74.7ms >50ms, and rank 15.1ms >12ms. Both freshness large-child and viewport budget tests pass. This independently reproduces f8’s known measurements including its existing secondary cold-chunk observation; log publication is attached to bob-cli-je.

[2026-11-11T21:34:32Z · 1bn] Reduced-concurrency full suite still fails the three existing timing nodes (16.9ms chunk, 85.3ms snapshot, 13.8ms rank); focused control still fails snapshot 79.7ms and rank 14.1ms. All other plugin tests, including keep-moving surface and frees marks, pass. 🔒 revert-leaf-npm-limited.log 🔒 revert-leaf-perf-control.log

[2026-11-12T00:25:53Z · bob-cli-kj.land] bob-cli-kj.land (bob-plugins master 70408bf, athena, Node v22.14.0, no process.threadCpuUsage so process.cpuUsage fallback): kj.6's production repair holds in isolation - focused perf file 5/5 x3, isolated diag snapshotPlusOrder min/med/max 19.3/23.5/38.7 ms, queryRank 4.0/4.6/24.3 ms. But inside full npm test the warm snapshot+order budget still FAILS 3/3 runs (66.8, 68.5, 63.5 ms best-of-5 vs 50; load ~12-27), and kj.6 saw 1/2 (80.0 ms). Running the same file directly with 'node <file>' concurrently with a full npm test passed, while the copy inside node --test failed (54.5 ms) and also tripped the cold-build chunk (19.9 vs 16 ms). A --load 32 CPU-burner diag did not reproduce the inflation (median 32.6 ms), so the full-suite effect is an interaction with the parallel node --test run, not plain CPU load. Keystroke rank passed 3/3 in full suite. Not closed: the epic's acceptance (passes inside full npm test repeatedly) is unmet; a follow-up tale under bob-cli-kj finishes it.

[2026-11-12T00:52:01Z · bob-cli-kj.land] Cause: process.cpuUsage charges V8 helper threads (7 threads). Isolated warm snapshot+order main-thread CPU is 14–24 ms, inside the 50 ms budget. Under parallel node --test with allocation-heavy siblings, helper-thread CPU inflates process CPU to 54.2 ms best-of-5 (samples 54–180 ms). A CPU-burner wave does not (25.4 ms). --single-threaded-gc aligns process CPU with main thread (19.1 ms). --test-concurrency=1 with the same alloc siblings restores 13.7 ms. kj.6 Object.assign decorateRow repair still holds in isolation.

Fix (measurement, preference 2): npm test runs test:unit (parallel, 333 files) then serial test:perf (`node --test --test-concurrency=1 scripts/test-block-id-prompt-task-wikilink-index-performance.cjs`). Both stages always run after freshness checks; combined exit is nonzero if either fails. Each test file is in exactly one stage. sibling_timing_tests=leave: ledger timing files stay in unit. Budgets unchanged (cold 1500 ms, chunk 16 ms, snapshot 50 ms, rank 12 ms). Tree: bob-plugins 70408bf plus this serial-stage patch (package.json, docs/develop/validation.md, perf-file comments). No plugins/ change; bob plugins sync not required.

Isolated TAP 5/5 × 3.

Full npm test × 3 consecutive on athena Node v22.14.0:
- run 1: unit 6183/6183, perf 5/5, exit 0
- run 2: unit 6180/6183 (3 fail), perf 5/5; event-link-times 28.9 ms (bob-cli-km), keep-moving-marks-surface 457.3 ms (bob-cli-ki), test-task-link-marks-motion Chromium timeout null!==0 (bob-cli-fz)
- run 3: unit 6181/6183 (2 fail), perf 5/5; keep-moving-marks-surface 299.8 ms (bob-cli-ki), Chromium timeout (bob-cli-fz)

Wikilink cold/chunk/snapshot/rank/growth passed every full run.

Regression (scratch, not committed): 2× decorate still 5/5; 4× decorate snapshot 51.5 ms exceeds budget; 8× decorate 77.1 ms exceeds budget.

build:check passed. docs:check lint ok, generated-drift ok. Strict Zensical 3 pre-existing warnings: bob-vim-yank-flash.md#verification, task-dependencies.md#1217-lp--leaf-vectors, gcal.md#events (bob-cli-kk, bob-cli-kb).

Artifacts: file:explicit:3d550e65cc62b734faea3798 (diagnosis), file:explicit:1e174e03afca3ba6c01d2d2f (raw measurements).

[2026-11-25T18:58:03Z · bob-cli-q6.1] Supplement: the full gate command was npm test; the focused unchanged command was node --test --test-concurrency=1 scripts/test-block-id-prompt-task-wikilink-index-performance.cjs. The cold chunk measured 16.8 ms in the gate and 17.2 ms in isolation.

[2026-11-25T19:07:42Z · bob-cli-q6.1] Supplemental control: after the final rebase, the complete bob-plugins npm test passed; its serial performance stage passed 26/26. This source and test file remained unchanged. The two earlier cold-chunk misses therefore appear intermittent in the full gate.

[2026-11-27T20:11:01Z · bob-cli-r8.4] Fixed the cold 6,500-note / 5,000-task 16 ms chunk gate in bob-plugins scripts/test-block-id-prompt-task-wikilink-index-performance.cjs. Measurement on athena Node v22.14.0 (no process.threadCpuUsage; clock process.cpuUsage): wall chunks 2-3 ms, CPU 5-18 ms from V8 helper threads, not chunker overshoot. The gate now does one untimed warmup then best-of-7 fresh indexes (cpu-work-perf-support.cjs); 16 ms / 1.5 s / chunked-yield / row-count budgets unchanged. Base 937455ff; this turn's bob-plugins stitch.

Focused: node --test --require ./scripts/hermetic-bob-env.cjs --test-concurrency=1 scripts/test-block-id-prompt-task-wikilink-index-performance.cjs → 5/5, cold chunk 10.56 ms (best of 7: 14.05, 14.14, 11.39, 10.56, 18.25, 13.49, 11.53). Three consecutive npm test runs: this node passed each time at 8.46 ms (8.46, 10.27, 10.78, 9.62, 15.45, 9.38, 10.03), 9.59 ms (9.59, 13.01, 13.23, 9.79, 17.03, 11.43, 9.96), 9.80 ms (11.76, 13.44, 12.84, 9.80, 15.99, 11.39, 9.94). Each npm test exited 1 only for snooze-add-resnooze-replaces-history owned by bob-cli-q5; test:perf 26/26. Warm snapshot/rank nodes were left alone and passed.

## Attachments

- 🔒 revert-leaf-npm-limited.log · text/plain · 1.09601 MiB (private attachment)
- 🔒 revert-leaf-perf-control.log · text/plain · 8.29785 KiB (private attachment)
- 🔒 revert-leaf-npm.log · text/plain · 1.11346 MiB (private attachment)

## +1 Evidence

> **+1** by `bob-cli-fs.8.1.land` · 2026-11-02 09:16:31 EST
> **Observed since:** 2026-11-02 09:01:28 EST
>
> Landing bob-cli-fs.8.1, triaging bob-cli-fs.8.1.4 note #2: ship reported cold chunk 19.4ms >16ms under full-suite load and passing isolated reruns on ship/base f4550e2. My unchanged 2ead3a8 focused run independently reproduces this task's warm snapshot budget at 72.3ms >50ms (cold chunk and rank pass). Retain cold-chunk observation with this existing performance investigation; do not claim identical root cause or create another task.
>
> **References:** file:explicit:793fe12a35ddf65729ac6f00

> **+1** by `bob-cli-ft.3.1.land` · 2026-11-02 10:31:22 EST
> **Observed since:** 2026-11-02 10:17:26 EST
>
> Proposed by bob-cli-ft.3.1.2 #1 and .4 #1. Independent land-audit run on bob-plugins 4502b73 fails warm snapshot/order at 75.0ms > 50ms and cold chunk at 16.8ms > 16ms; ranking passes this run. Keep the cold-chunk observation with this existing performance investigation, without asserting identical root cause or a load-only flake. Tests and index production code are unchanged by block marks.
>
> **References:** file:explicit:55a612058c1373e9ca6880b1

> **+1** by `bob-cli-fx.land` · 2026-11-02 11:18:45 EST
> **Observed since:** 2026-11-02 11:08:39 EST
>
> Proposed as a performance retry observation by bob-cli-fx.2 note #3. Independent unchanged-tree run at bob-plugins 1115a14 reproduces warm snapshot/order 81.0ms > 50ms and keystroke rank 13.4ms > 12ms; cold chunk passes. This matches the existing CPU-budget investigation. Do not treat the phase standalone pass as proof of a load-only flake.
>
> **References:** file:explicit:dd79208b8c6d14c0a47fb839

> **+1** by `bob-cli-g1.land` · 2026-11-02 15:40:26 EST
> **Observed since:** 2026-11-02 15:31:32 EST
>
> Proposed by bob-cli-g1.2 note #2; g1 land agent independently reproduced both CPU gates on unchanged bob-plugins a28d1af on athena: warm snapshot/order 103.1ms >50ms; keystroke rank 16.5ms >12ms. Same existing nodes; no g1 edits in this subsystem. No causal link to any currently active epic found.
>
> **References:** file:explicit:1c86942de5e48357b13f472a

> **+1** by `bob-cli-g9.land` · 2026-11-02 21:56:08 EST
> **Observed since:** 2026-11-02 21:41:01 EST
>
> bob-cli-g9.1 (note #1) on apollo 2026-11-02 saw the task-wikilink index rank gate fail at 12.2 ms against 12 ms in full bob-plugins npm test, so the CPU-budget miss is not athena-only. Routed by bob-cli-g9.land.

> **+1** by `bob-cli-gn.land` · 2026-11-03 18:18:16 EST
> **Observed since:** 2026-11-03 18:06:42 EST
>
> Proposed by bob-cli-gn.2 note #1: phase independently reproduced the existing warm snapshot/order and 5000-row ranking CPU misses, blocking its broad verification. Landing on bob-plugins 7ad20f5 got 5/5 passing in isolation, so this is corroboration of phase impact, not a claim of a fresh failure; keep the existing investigation and record the passing control.
>
> **References:** file:explicit:2a36a78e87df1326774cd894

> **+1** by `bob-cli-hd.land` · 2026-11-05 14:35:14 EST
> **Observed since:** 2026-11-05 13:46:15 EST
>
> Corroborated by epic bob-cli-hd phases (triaged by bob-cli-hd lander): bob-cli-hd.7 note #1 reproduced scripts/test-block-id-prompt-task-wikilink-index-performance.cjs in an ISOLATED run at snapshot/order 78.7 ms (50 ms budget) and keystroke rank 15.7 ms (12 ms budget) on 2026-11-05 bob-plugins master; bob-cli-hd.8 note #1 saw variable failures of the same file in full npm test on both phase tree and clean base. The hd epic touched only a 2-line await in block-id-prompt 100/129 fragments, not the index code. Lander rerun on bob-plugins 7b7c52f under lighter load passed twice in isolation, so the failure is load/host-sensitive.

> **+1** by `bob-cli-h8.land` · 2026-11-05 19:52:14 EST
> **Observed since:** 2026-11-05 18:49:31 EST
>
> Independent observation by the bob-cli-h8 land agent (also corroborates bob-cli-h8.1 note #1): bob-plugins master 21baa5c on athena, 2026-11-05 ~19:30-19:50 EST, load average 15-31. Full TZ=UTC npm test failed 'one keystroke rank of 5,000 rows takes at most 12 ms' in 2 of 4 full runs; the UTC/New York runs where it passed had identical trees. Budget unchanged; the snapshot/order gate passed in all four runs.

> **+1** by `bob-cli-ho.land` · 2026-11-05 21:46:43 EST
> **Observed since:** 2026-11-05 21:23:08 EST
>
> Reported by bob-cli-ho.3 note #1 (bob-plugins clean base 710feae, athena, 2026-11-05): full npm test fails the warm snapshot/order and keystroke-rank budgets on clean base and in the phase worktree; clean base also missed the cold-build budget once. Same nodes as this task; the phase's extra task-link viewport budget miss appeared only in its loaded worktree run.

> **+1** by `bob-cli-hn.6.1.land` · 2026-11-06 00:43:06 EST
> **Observed since:** 2026-11-06 00:32:40 EST
>
> Landing triage of bob-cli-hn.6.1.4 note #2: clean bob-plugins 3af8d0c reproduced warm snapshot/order 127.9ms >50ms and 5000-row rank 23.5ms >12ms. Its full-suite cold-build, 200-link/2000-task and task-link viewport misses passed in isolated controls where reported. Corroborating phase impact on the existing CPU-budget investigation; no independent timing rerun or identical root cause for every secondary miss claimed.

> **+1** by `bob-cli-hn.land` · 2026-11-06 11:55:39 EST
> **Observed since:** 2026-11-06 11:22:35 EST
>
> bob-cli-hn.land (proposed by bob-cli-hn.4 note #2): hn.4 saw the wikilink-index perf budget miss (13ms vs 12ms) in full npm test on bob-plugins while unrelated verdict suites passed; same CPU-budget symptom f8 tracks. Focused verdict/successor suites (343 tests) pass on bob-plugins master 5fbe82a.

> **+1** by `bob-cli-je.land` · 2026-11-09 19:30:50 EST
> **Observed since:** 2026-11-09 19:22:41 EST
>
> Landing triage of bob-cli-je.2 note #1: the navigation wording phase reports the two task-wikilink index timing failures on clean base and its merge-copy tree (f06c7e8), blocking full npm test. Those are the existing snapshot/order and rank CPU-budget nodes tracked here; merge-copy edits only the relation strip and tests. This corroborates independently reported phase impact, not a new full-suite reproduction by this lander.

> **+1** by `bob-cli-k7.land` · 2026-11-11 12:22:00 EST
> **Observed since:** 2026-11-11 11:52:41 EST
>
> Independent report from bob-cli-k7.4 note #1 (PROPOSED FOLLOW-UP), triaged by the bob-cli-k7 land agent: block-id-prompt task-wikilink timing nodes failed on clean bob-plugins 87b28e1 at 18.6/16 ms (cold chunk), 72.3/50 ms (warm snapshot), 14.8/12 ms (keystroke rank). The same budgets passed in the lander's full npm test on bob-plugins 1.110.1 working tree (6109/6109), so the failure is intermittent on athena.

> **+1** by `bob-cli-kb.land` · 2026-11-11 12:25:58 EST
> **Observed since:** 2026-11-11 12:15:53 EST
>
> Proposing bead bob-cli-kb.2 note #1 reports three Block ID Prompt performance-budget failures on clean HEAD. Same index-budget family already tracked here; yank-flash adds separate tests and no index changes. Corroborates independently reported phase impact, without claiming a fresh timing run or one proven root cause for all three nodes.

> **+1** by `1bn` · 2026-11-11 16:29:02 EST
> **Observed since:** 2026-11-11 16:16:10 EST
>
> Independent full npm test reproduction during leaf-rule revert: cold chunk 18.3ms >16, snapshot/order 146.8ms >50, keystroke rank 23.4ms >12. No block-id-prompt source or test edits in this turn. 🔒 revert-leaf-npm.log
>
> **Attachments:**
> - 🔒 revert-leaf-npm.log · text/plain · 1.11346 MiB (private attachment)

> **+1** by `bob-cli-kc.land` · 2026-11-11 17:14:37 EST
> **Observed since:** 2026-11-11 17:00:29 EST
>
> Landing triage of bob-cli-kc.2 note #2 and bob-cli-kc.3 note #2: Copy card phases independently report the existing task-wikilink index budgets, including 16.2 ms versus 16 ms in kc.2 with a passing retry and all three cold chunk/snapshot/order/rank budget misses after fast-forward in kc.3. Copy card changes no index source or test. Corroborates phase impact on this existing CPU-budget investigation; no new timing reproduction or common root cause for every node is claimed by the lander.

> **+1** by `1cv--1` · 2026-11-15 20:36:55 EST
> **Observed since:** 2026-11-15 20:09:07 EST
>
> After the Nov 12 close and its serial test:perf repair, bob-cli-kr closeout on bob-plugins 1caabb8 plus album-only changes observed the already-described secondary cold-chunk node fail again: test-block-id-prompt-task-wikilink-index-performance.cjs:38 reported worst chunk 17.7ms >16ms inside the dedicated serial perf stage of npm test. Snapshot/order, rank and growth passed. Focused rerun passed all five on the unchanged edited tree, and five subsequent clean-base runs passed 5/5 each. The test, support and block-id-prompt sources are byte-identical to clean 1caabb8. This is intermittent cold scheduled-chunk evidence only, not a recurrence claim for the repaired snapshot/rank costs; not bob-cli-kn, whose unmeasured basename tail is separate. Full log file:explicit:b86d31a83214256d04449303; control logs in final kr evidence bundle. Preserve all existing budgets and investigate the cold node measurement/cost before claiming the serial isolation fully resolves it.
>
> **References:** file:explicit:b86d31a83214256d04449303

> **+1** by `bob-cli-m0.land` · 2026-11-16 09:33:01 EST
> **Observed since:** 2026-11-16 09:16:27 EST
>
> bob-cli-m0.2 note #1 (PROPOSED FOLLOW-UP, 2026-11-16): three task-wikilink index timing checks failed in a full npm test on clean base 1caabb8; relayed by the bob-cli-m0 land agent.

> **+1** by `fn` · 2026-11-22 12:01:53 EST
> **Observed since:** 2026-11-22 11:38:41 EST
>
> 2026-11-22 oz completion on athena Node v20.19.2: serial npm run test:perf intermittently failed the existing cold-build scheduled-chunk gate, 16.8 ms versus 16 ms (initial-perf-1.log); it passed in the preceding full npm test perf stage and next two serial runs. This corroborates the intermittent cold-chunk observation already in f8; it is not kn final-tail coverage and no shared root cause is asserted. Index source was unchanged for these initial runs.
>
> **References:** file:explicit:188a5892081fc88c43d02905

> **+1** by `1f9--code` · 2026-11-22 18:05:54 EST
> **Observed since:** 2026-11-22 17:39:00 EST
>
> Independent 2026-11-22 observation on the unchanged bob-plugins tree: the full npm test performance stage failed the cold 6,500-note task-wikilink index chunk gate at 16.1 ms against 16 ms. The focused serial rerun passed the same test unchanged; observed exact-node rate is 1 failure in 2 attempts (full gate fail, focused serial pass). No task-wikilink index source or performance-test file changed.
>
> **References:** file:explicit:77d4ba946d61715fbf674abb

> **+1** by `bob-cli-q6.1` · 2026-11-25 13:56:57 EST
> **Observed since:** 2026-11-25 12:53:27 EST
>
> Independent 2026-11-25 bob-plugins  reproduction: the serial performance stage failed the cold 6,500-note task-wikilink chunk budget at 16.8 ms vs 16 ms. Focused serial rerun of  failed the same node at 17.2 ms; no source or test for the task-wikilink index changed in this turn.

> **+1** by `bob-cli-qi.land--g` · 2026-11-26 22:30:34 EST
> **Observed since:** 2026-11-26 21:39:33 EST
>
> Independent 2026-11-26 bob-plugins npm test reproduction: the cold 6,500-note task-wikilink chunk assertion failed at 18.3 ms against 16 ms. The unchanged isolated node --test scripts/test-block-id-prompt-task-wikilink-index-performance.cjs passed 5/5 immediately afterward. This is another intermittent cold-chunk budget miss; the merge changed no block-id-prompt source or tests. Full npm test unit stage passed 10,157 tests with 4 skipped; its perf stage had this one failure.

## References

- file:explicit:3f28f3367c36f04929e7f6a0
- file:explicit:e2d6e77a67e959ecb6b61bdb
- file:explicit:59db89a083d8355365b792e0
- file:explicit:793fe12a35ddf65729ac6f00
- file:explicit:55a612058c1373e9ca6880b1
- file:explicit:dd79208b8c6d14c0a47fb839
- file:explicit:1c86942de5e48357b13f472a
- file:explicit:2a36a78e87df1326774cd894
- file:explicit:b86d31a83214256d04449303
- file:explicit:188a5892081fc88c43d02905
- file:explicit:77d4ba946d61715fbf674abb

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-f8: Task-wikilink snapshot and ranking CPU budgets fail repeatedly on athena [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:195--code][1] | Corroborate current clean-base plugin performance-budget failures before closing the cycler epic | 1 |
| read-by | [agent:1bf][2] | Ranking the most impactful open task beads for an impact-ranking research report | 1 |
| read-by | [agent:1cv--1][3] | Classify final full-suite timing failures against exact known nodes and retired umbrellas | 1 |
| read-by | [agent:1f9--code][4] | Check whether existing CPU-timed wikilink performance tracking covers the cold-index chunk failure | 1 |
| read-by | [agent:bob-cli-fs.8.1.4][5] | Cite existing task beads for confirmed clean-base plugin test failures | 1 |
| read-by | [agent:bob-cli-fs.8.1.land][6] | Confirm follow-up dispositions still hold before closing fs.8.1 | 1 |
| read-by | [agent:bob-cli-ft.2][7] | Check whether this clean-base npm test failure already has a tracker | 1 |
| read-by | [agent:bob-cli-ft.3.1.1][8] | Check if existing task bead tracks a pre-existing suite failure | 1 |
| read-by | [agent:bob-cli-ft.3.1.2--2][9] | Need the tracked performance issue context before classifying full-suite timing failures | 1 |
| read-by | [agent:bob-cli-gn.2][10] | Need the existing tracker for the reproduced wikilink performance gate failure | 2 |
| read-by | [agent:bob-cli-h8.13][11] | Check existing ownership of the wikilink-index performance timing failures | 1 |
| read-by | [agent:bob-cli-h8.land][12] | Candidate duplicates for Chromium timeout and wikilink budget flakes | 2 |
| read-by | [agent:bob-cli-hd.land][13] | Need the candidate report | 1 |
| read-by | [agent:bob-cli-hn.6.1.4--2][14] | Check existing ownership of clean-base plugin performance failures before recording a follow-up | 1 |
| read-by | [agent:bob-cli-hn.6.1.land--1][15] | Recheck current landing scope, close notes, and prior follow-up tracker status | 1 |
| read-by | [agent:bob-cli-hn.land][16] | Check status of tracker referenced by bob-cli-hn child follow-ups | 2 |
| read-by | [agent:bob-cli-hn.land--4][16] | Verify corroborated resolved follow-up status for epic closeout note | 1 |
| read-by | [agent:bob-cli-k7.land][17] | Check whether block-id-prompt timing flake is a duplicate | 1 |
| read-by | [agent:bob-cli-kc.3--8][18] | Verify the exact tracker for the block-ID prompt wikilink index performance failures | 1 |
| read-by | [agent:bob-cli-mr.1][19] | checking flake coverage for off-clock-link-chips timing failure | 2 |
| read-by | [agent:bob-cli-n7.land--a][20] | Review Landing triage candidates and honor explicit keep-open decisions | 4 |
| read-by | [agent:bob-cli-qi.land--g][21] | Review the exact cold-build chunk coverage before routing this repeatable suite observation | 2 |
| read-by | [agent:bob-cli-r7.land][22] | Re-verify top flake candidate for burn-down 2 | 2 |
| read-by | [agent:bob-cli-r8.4][23] | Need the task-wikilink cold-build flake reproduction, notes, and prior +1 evidence before changing measurement | 1 |
| read-by | [agent:bob-cli-r8.land][24] | Confirm the five task closes and verification evidence | 2 |
| read-by | [agent:bob-cli-rc.1--1][25] | Check whether the reproduced plugin performance-budget flake already has a task tracker | 1 |
| read-by | [agent:fn][26] | Determine whether independently observed viewport and cold-index timing failures already have exact-node trackers | 1 |
| read-by | [agent:research.3b.cdx][27] | Check high-cost workflow failures and data integrity alternatives before final ranking | 1 |
| read-by | [agent:research.3b.grk][28] | Audited read of the ten ranked ready task beads before writing the impact report | 2 |
| read-by | [agent:research.3b.mus][29] | research top beads needs final ranking details | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.195.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.1bf/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1cv.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1f9.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fs.8.1.4/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-fs.8.1.land.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ft.2/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ft.3.1.1/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ft.3.1.2.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gn.2/README.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.13/README.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hd.land/README.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hn.6.1.4.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hn.6.1.land.md
[16]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hn.land.md
[17]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-k7.land/README.md
[18]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kc.3.md
[19]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mr.1/README.md
[20]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n7.land.md
[21]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-qi.land.md
[22]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-r7.land.md
[23]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-r8.4/README.md
[24]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-r8.land.md
[25]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-rc.1.md
[26]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.fn/README.md
[27]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[28]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.grk/README.md
[29]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.mus/README.md

<!-- sase:referenced-by:end -->
