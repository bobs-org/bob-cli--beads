# Bead: bob-cli-t1.15 — Finish the capture-latency epic — repair its regressions and take the Mac acceptance

[Bead Pages](../README.md) / [bob-cli-t1](README.md) / bob-cli-t1.15

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.land.md) · **Assignee:** `bob-cli-t1.15.land`
**Created:** 2026-12-03 03:54:30 EST · **Closed:** 2026-12-03 13:04:22 EST
**Plan:** [202612/capture\_latency\_land\_repairs.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_latency_land_repairs.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_latency_land_repairs.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_latency_land_repairs.md

<!-- sase:links:end -->

## Description

Every regression the capture-latency epic (bob-cli-t1) introduced is fixed. bob-cli's clippy gate and lib tests no longer fail on t1 code, and the request caches stop leaking outside a capture batch. bob-mac-capture master builds and passes CI with the snapshot-store tests t1.13 owed, and a cancelled parse can no longer wedge its lane. The Mac p95 acceptance that t1.14 skipped is measured and recorded.

## Notes

[2026-12-03T14:04:23Z · bob-cli-t1.15.land] FOLLOW-UP TRIAGE COMPLETE before remaining-work tale: reviewed all five PROPOSED FOLLOW-UP entries. (1) t1.15.1 #2 areas CLI failures: declined as resolved by e8c5aa74 / closed bob-cli-t6.8.1, whose close note reports all 16 focused CLI tests and workspace tests green; inspected the fixture repair. (2) t1.15.2 #1 docs budgets: declined new tasks. Current count_words: configuration 5967, json-outputs 5980, vault-format 5997, plugin nav 5984, plugin-apis 7999 (under develop 8000); validation 9308 is warning-level, not the claimed blocking failure. Existing parent t1 triage already distinguished develop warnings; the four reference errors were repaired by intervening docs and Areas work. (3) t1.15.3 #2 in-app signposts: created small feature bob-cli-tq, ready, under the approved bench-only fallback; exact measurement procedure and source bead recorded. (4) t1.15.3 #3 budget misses: forwarded Mac artifact and all covered lane numbers from note #1, plus route @ p95 147 ms, via +1 on bob-cli-tg; same capture-complete profiling/transport investigation, so no duplicate task. Declined a default full-payload bug: the accepted <300 KB budget explicitly requires opt-in open-first, while this benchmark uses the unchanged full payload. This is not evidence that -O fails. (5) t1.15.3 #4 literal-query coverage: reproduced the exact node (1 failed, 1 passed), +1 bob-cli-fo and DISCOVERED ISSUE bob-cli-tk (phase tk.1 owns reversal/docs). Also +1 bob-cli-tf for independently reproduced non-t1 clippy errors. All proposals have a disposition; snapshot invalidation defects belong to this epic, not a new task.

[2026-12-03T14:07:04Z · bob-cli-t1.15.land] LAND VERIFICATION / REMAINING WORK: audited this epic, all three children and every note, approved plan and six governing decisions; inspected Rust 1157a309 and acceptance 8426786c plus all five Mac repair commits through 22e0d5e2. RequestScope guards all three caches on entry/drop and bypasses them outside capture; unchanged TTL sweep excludes today, cold empty relation/drawer caches persist; t1 clippy sites repaired. Mac lane-turn defer precedes cancellation, snapshot/open-first tests are present, returned query handling and argument/return build fixes landed. Independently confirmed successful CI run 47109572222 at c7c1531a and fetched that object: its tree equals 22e0d5e2. AppDelegate.swift:121 correctly starts the launch refresh. Mac benchmark artifact was read and matches the runbook. Drift since epic creation (b246aedf/e43c9a6c/312456f9/9a592c46/a9739ea0/e8c5aa74/1b566fd6) does not conflict with the Rust repair. Active Go To reversal tk needs snapshot-probe contract integration.

Remaining epic work found in actual source: (1) CapturePanelModel.swift:10699 drops relevant events when the snapshot store is empty; an event during initial refresh is lost. Older in-flight refresh replies call finishRefresh and clear a newer dirty mark, including while hidden. Add epoch-aware invalidation/freshness and deterministic in-flight tests; dirty snapshots must not bypass current completion authorization. (2) taskGoto probe is literal slash while current Rust grammar 42 still uses backslash; verify against real current Bob responses and integrate the tk reversal rather than relying on fake-bob context fixtures. (3) runbook paint/settle Met verdicts currently rely only on CLI wall time; distinguish that from the pending app session, and distinguish default full payload from opt-in budget. (4) t1.15.1 A/B routed p95 was +29.1 percent against the approved <=20 percent condition; repeat a matched representative comparison and investigate only a persistent repair-caused regression, rather than accepting an outlier assertion as proof.

Verification: just check via ToolRun 22f5c9b8356fe79a384568a1d11812f4 failed only on the three pre-existing bob-cli-tf clippy sites; fmt passed, tests were not reached. Focused docs token coverage reproduced the tk-owned failure. No check-full. No epic-symbol entries and no just symvision recipe at this baseline. All five follow-up proposals were triaged in the preceding note. A validated medium tale sase_plan_capture_snapshot_finish.md owns the remaining repair and this epic closeout, followed by full parent-plan bob-cli-t1 readiness review. Leave both epics and their plan statuses open until that work is verified.

[2026-12-03T15:08:35Z · bob-cli-t1.15.land] capture_snapshot_finish WIP: Swift epoch/probe/docs landed in working tree (uncommitted, carried to CI follow-up). Routed dry-run interleaved A/B (20+20 samples, same private cache): pre d962ee6a p50 16.013/p95 20.174 vs post p50 18.475/p95 22.681, bytes identical 882, delta p95 +12.4% within 20% gate; full samples in artifact. Mac portable-check 3050/0 pass; scratch bundle+typecheck PASS on mac; just check red only on pre-existing tf sites (pomodoro_close.rs:368/:385, clip_placement.rs:489); bench self-test OK; docs-check single known tk-owned token failure. Staged macos-ci-check monitor z933c5 has wrong cwd (workspace not mac-capture); follow-up must re-run with -C <mac-capture path> then close per plan.

[2026-12-03T15:40:02Z · bob-cli-t1.15.land] IMPLEMENTATION COMPLETE, GATE PENDING (grammar-43 integrated): (1) Epoch invalidation in CaptureCompletionSnapshotStore (currentInvalidationGeneration; markDirty/invalidate bump; finishRefresh(expectedInvalidationGeneration:) no-ops on stale epoch) + CapturePanelModel (capture epoch at refresh start; drop stale replies; require all 5 pools or stay dirty without retry; DidChange counts every relevant event even when empty; hidden marks dirty with no new process; visible coalesces to one follow-up). (2) Go To probe now ("/",1) for LANDED grammar 43: bob-cli-tk.1 landed 2cd09bff after work started, so fast-forwarded b817d49d->2cd09bff and re-pointed the probe from backslash to slash; fake-bob \" branch removed (real 43 backslash is prose); diagnostics wording updated. Bob-confirmed on a grammar-43 debug binary: "/"->task_goto, "\\"->prose/None. (3) capture-performance.md verdicts now CLI-only with tq owed; payload row is opt-in -O only. (4) Routed dry-run matched A/B stands: 20+20 samples, bytes 882 identical, p95 +12.4% within 20% gate. VERIFIED: just check red only on pre-existing tf sites (pomodoro_close.rs:368/:385, clip_placement.rs:489); lib guards 719 pass; bench self-test OK; docs-check 449 pass (tk fixed the token failure); portable-check 3050/0; scratch bundle+typecheck PASS on final tree. NO epic-symbols; no symvision recipe. NEXT: staged z933c5 WILL FAIL (wrong cwd: workspace root, flag was --cwd not -C). Re-run from the mac checkout: sase monitor start -C <bob-mac-capture checkout path> -p verify --timeout 95m --next <closeout> -- ./Scripts/macos-ci-check ; watch exact-SHA to green; then close t1.15 carrying the 5 triage outcomes, recheck parent t1 per plan step 4, set plans 202612/capture_latency_land_repairs.md (and capture_panel_latency.md if t1 complete) status done, final-declare commits for bob-cli, bob-mac-capture, plans.

[2026-12-03T16:46:34Z · bob-cli-tk.2--3] DISCOVERED ISSUE: CaptureCoreTests.BobProcessClientTests.testBackgroundCompletionLaneDoesNotKillKeystrokeCompletion (added by bob-cli-t1.9 in bb977022; its lane-waiter code was reworked by 1210957e and t1.15.2's 6e1b0638) fail-then-passed on an unchanged tree. bob-mac-capture push run 47139700828 at 58b5cfd5 (bob-cli-tk.2, which only touched CapturePanelModel.swift, CaptureAliasTip.swift, and fake-bob capture-rewrite branches, never BobProcessClient or fake-bob capture-complete): attempt 1 failed the Test step with 1 unexpected failure, BobProcessClientTests.swift:26 boundedValue caught "expired", test duration 7.165s (log lines 78693-78695, 15:50:28-15:50:35Z). Attempt 2 on the same SHA was green in every step. The test also passed in macos-ci-check run 47132745988 (snapshot 131cc8e4) and on the parent push run 47139029251 (bc20dd87). Reading the timing: the test awaits boundedValue(background) and then boundedValue(keystroke), each with a 5s bound and FAKE_BOB_CAPTURE_COMPLETE_DELAY_SECONDS=0.35. So the background "//" reply took about 2.2s, and the concurrently launched keystroke "+" call on the default lane still had not returned 7.2s after launch. That fits a latest-wins lane waiter that is parked or resumed late more than generic runner slowness, though runner load is not ruled out. Impact: an intermittent red Test step on any bob-mac-capture push, and possibly a real keystroke-lane stall behind a background completion. Suggested check: stress-run this test (and its lane siblings) in a loop on the macOS runner, and audit the resume-once waiter and lane handoff when a background-lane request is in flight. Recorded here instead of as a new task bead because t1.15's scope is repairing t1's lane regressions.

[2026-12-03T17:25:11Z · bob-cli-t1.15.land] GATE EVOLUTION (same tale, no scope change): first gate draft required all 5 pools to STORE (all-or-nothing). CI proved that unworkable: fake-bob answers bare # as route and bare = as null-context by design, so taskType/pomodoroStartName can never store in tests, wedging every refresh dirty (5 snapshot tests red incl. 2 pre-existing). Revised contract: clean requires (a) epoch still current AND (b) every expected lane ANSWERED (nil = errored lane -> dirty + followUp-only retry). Wrong-context answers are rejected by the store with live-fetch fallback and never block. Second bug found by the same CI: show/access during a stale in-flight refresh was swallowed (non-force never set followUp) -> added completionSnapshotRefreshInvalidationGeneration so a later request records one coalesced follow-up only when the epoch moved since the flight started (launch+quick-show with no events costs nothing extra). Third CI round: all 10 snapshot tests green; 2 unrelated timing-bound failures (lane boundedValue expired; relation 2s-delay/9s-debounce timeout) in code paths this tale does not touch -> re-runnin

… and 2553 more characters

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.15.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.15.land.md) | [bob-cli-t1.15](bob-cli-t1.15.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9cf8851`](https://github.com/bobs-org/bob-cli/commit/9cf8851d14e70b51a0d6575566a1f2131f85fa73) | docs(capture): label paint/settle rows CLI-only with app acceptance owed on bob-cli-tq | [bob-cli-t1.15](bob-cli-t1.15.md) | 2026-12-03 13:07:15 EST |
| bob-mac-capture | [`bob-mac-capture@6debe14`](https://github.com/bobs-org/bob-mac-capture/commit/6debe14d9f409494a015bcad4898baf75bcbd437) | fix(capture): epoch-aware snapshot invalidation and grammar-43 Go To probe | [bob-cli-t1.15](bob-cli-t1.15.md) | 2026-12-03 13:08:10 EST |
| bob-cli--plans | [`bob-cli--plans@4b026e5`](https://github.com/bobs-org/bob-cli--plans/commit/4b026e54451631a5fa9ee4430a1f2d398ac551cd) | chore(plans): mark capture-latency repair and panel epics done | [bob-cli-t1.15](bob-cli-t1.15.md) | 2026-12-03 13:08:57 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t1.15.1][1] | Need parent epic DECISIONS, plan, and remaining work context | 1 |
| read-by | [agent:bob-cli-t1.15.3][2] | Need parent epic scope for mac-accept | 1 |
| read-by | [agent:bob-cli-tk.land][3] | Check whether t1.15's Go To snapshot probe concern is resolved by bob-cli-tk grammar 43 | 1 |
| read-by | [agent:bob-cli-ur.land][4] | Check prior notes on background lane flake | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.15.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.15.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tk.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ur.land/README.md

<!-- sase:referenced-by:end -->
