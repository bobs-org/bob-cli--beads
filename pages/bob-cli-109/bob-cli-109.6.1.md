# Bead: bob-cli-109.6.1 — Ask how long a planned task took in Bob Mac Capture

[Bead Pages](../README.md) / [bob-cli-109.6](bob-cli-109.6.md) / bob-cli-109.6.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-109.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.md) · **Assignee:** `bob-cli-109.6.1.land`
**Created:** 2026-12-17 10:05:49 EST · **Closed:** 2026-12-18 01:38:34 EST
**Plan:** [202612/mac\_took\_step.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/mac_took_step.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/mac_took_step.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/mac_took_step.md

<!-- sase:links:end -->

## Description

Preview Bob's offer, let the user choose a duration or skip, and carry that choice through successor and route decisions into one guarded capture. An old Bob keeps its current behavior and canceling leaves the task open.

## Notes

[2026-12-18T03:19:22Z · bob-cli-109.6.1.land] LAND REVIEW — all four phases closed done, no NO COMMIT notes on children, no previous epic note, no epic symbols here or on bob-cli-109.6. Read plan:202612/mac_took_step.md, the enclosing plan and final choices, all 26 child notes and Mac history 67e35cf0..b97b543c. Verified protocol 98cc6e06, selection db82e77f/f5d357d0, continuation 04bcfa73/cc180b8f and panel 17e49145/b97b543c against source, tests and docs. Default five, instant clean digits, confirmed warnings, explicit zero, no running-session prompt, Bob-owned timing, explicit successor, jump, fresh guards and cancellation are represented. Mac 441d8812 fixed build, 9362f2b9 is independent refs work, 58798b94 repaired the editor test harness. Reviewed bob-cli 6b290975..0523ef49. Only cf0d0b16 changed Took output. Regenerated all nine fixtures twice against bob b9bcc029 (HEAD differs only in docs), refreshed the created block role from changed to recorded and confirmed byte parity. Real isolated guarded close yielded READ 1450-1455, no Gap Note for a 55-minute gap. Confirmed missing CLI gesture to bob-cli-109 per enclosing phase #1. Parent phase #2 was plan-only delegation, evidenced by the linked plan and seven Mac bead commits. No Rust, plugin, release or memory work here.

[2026-12-18T03:19:29Z · bob-cli-109.6.1.land] REMAINING WORK — Keep this epic open for a tale. With the generator SIMPLE_DAY and a done task, a plain dry run on !dev:task plus !dev:done, reversed order, or duplicate !dev:task returns one completed eligible and one already_done item. Adding -T 1 returns took_ambiguous. CaptureTookOffer.availability currently counts only completed actions instead of whole task_complete items. The mixed Buy milk fixture also draws the unchosen fallback move into FIX because the batch block suppression is single-only. BobProcessClient checks -T before awaiting the lane but does not compare its proven identity again at launch. Tests cover replacement before capture only. Address the batch gate, preview and launch guard with regressions and accurate compatibility docs before closing.

[2026-12-18T03:21:12Z · bob-cli-109.6.1.land] FOLLOW-UP TRIAGE — 13 entries, all covered. bob-cli-109.6.1.1 #2 and bob-cli-109.6.1.4 #1 → ready small bob-cli-10r, paired Mac timing, relayed to bob-cli-109.6 under the approved no-session exception. No valid A/B yet. bob-cli-109.6.1.2 #10 → ready small bob-cli-10q, restore the skipped move-header test from c0dd1e22, confirmed in runs 50207344791 and 50211179855. bob-cli-109.6.1.2 #7/#8/#12, bob-cli-109.6.1.3 #3/#5 and bob-cli-109.6.1.4 #2 → one +1 on bob-cli-10o. Verified all six assertions in job 154855836812 and the subsequent 58798b94 repair in job 154842996869 (run 50207344791, both tests passed, 6562 tests, one skipped, bundle through install green). Declined duplicate tasks. bob-cli-109.6.1.1 #3 and bob-cli-109.6.1.3 #1 → no outstanding retry task. Hosted capacity misses produced no code verdict and were superseded by actual builds and later tests, including all seven Took suites passing in run 50211179855. bob-cli-109.6.1.3 #2 → no new task, 441d8812 corrected argument order, nonoptional client use and visibility. Later Mac builds passed including b97b543c run 50214590326 Build. Verify the integrated snapshot before closing.

[2026-12-18T03:36:01Z · bob-cli-109.6.1.land] LAND VERIFICATION — just check passed on 0523ef49 (SASE run 37d13e1d1e248cb3327a38793d8fdf03, 16,520 passed, 6 ignored, 0 failed). Mac just check-scripts passed 79 tests including docs-test, and git diff --check passed. Using the new HEAD binary, all nine generator fixtures matched byte-for-byte on two runs after the recorded role update. Both 0 and 1 gave took_ambiguous for each of the three two-close cases. For RICH_DAY and x=fix1~1230 with !dev:task, both item orders succeeded with correct guards for 1 and 0. All four stale-window attempts refused without changing the notes. The standalone READ record still returned null gap_note. Keep the epic and parent phase open until the remaining tale is implemented and verified.

[2026-12-18T06:38:34Z · bob-cli-109.6.1.land--4] LANDED & VERIFIED — bob-mac-capture 25a0677aa43c3570ea5ecc62c461650a783828a6 (tree b8baebf3de6b9a95c411f467322055f8148f8261). Exact-SHA green master CI run https://github.com/bobs-org/bob-mac-capture/actions/runs/50235263129 (job 154934642466): Check scripts, Lint Swift formatting, Build, Test (6582 executed, 1 pre-existing skip ProjectTaskMovePickerPresentationTests.testResponseDecodesMoveHeader tracked on bob-cli-10q, 0 failures; all 97 CaptureTook* tests passed: CardDesign 4, HostedPanel 15, KeyMapper 6, RibbonLayout 7, Selection 22, Submission 18, Took 25; testTookRechecksExecutableIdentityBeforeProcessLaunch 0.054s and testBackgroundCompletionLaneDoesNotKillKeystrokeCompletion 2.657s passed), Bundle, Verify plist and signature, Launch smoke test, and Install and reinstall all concluded success. Precommit snapshot 45e7938f91cb62b3b9dd0cc0d453eefc0f453527 (identical tree b8baebf3de6b9a95c411f467322055f8148f8261) run https://github.com/bobs-org/bob-mac-capture/actions/runs/50235353534 passed all 97 CaptureTook* tests, testTookRechecksExecutableIdentityBeforeProcessLaunch (0.057s), and both bob-cli-10o tests, failing only pre-existing bob-cli-v4 flake testBackgroundCompletionLaneDoesNotKillKeystrokeCompletion (8.516s; +1 corroboration recorded on bob-cli-v4). Baseline green runs: 50218506109 (f8287adfcfb670b101a9abbbb05fda726e48fa69, 6575 tests) and 50214590326 (b97b543c8e0eb3b101e0471d022457776a9ee93d, 6575 tests); repaired hosted-panel failures in runs 50223632967 (96957a81) / 50223736752 (01263c67) and 50229569108 (40626ad4) / 50229659773 (271530be). Local checks on 25a0677a & bob-cli 0523ef4958bad7190b477ff44a96cf2e8eb61490: bob-mac-capture git diff --check 67e35cf0..25a0677a clean, just check-scripts passed (bash -n on 19 scripts + 79 Python unit tests: 9+43+9+18), fake-bob capture-parse relation_grammar:1 probe passed, CaptureTookHostedPanelTests has 0 lines >100 chars; bob-cli cargo fmt --check clean; bob-cli just check-scripts passed all prior script suites and 151/152 install_ui tests (1 pre-existing bob-cli-rf live PTY timing flake passed 1/1 in 1.992s on immediate rerun, +1 recorded on bob-cli-rf; bob-cli-109.6.1.land--2 passed 152/152); isolated ~/.cargo/bin/bob (0.10.0+51.gb9bcc02, b9bcc029..0523ef49 docs-only across 18 docs/*.md files) passed all 6 took_ambiguous cases (-T 1/-T 0), all 4 RICH_DAY x=fix1~1230 + !dev:task orders (-T 1/-T 0), and stale pomodoro_past_windows_changed refusal without modifying dev.md. Per bob-cli-109.6.1.land--2 on identical 25a0677a tree: athena just portable-check (3490 executed, 1 skipped on bob-cli-10q, 0 failed) + 0 swift-format lint warnings in CaptureTookHostedPanelTests.swift; Mac scratch Scripts/bundle.sh (304.16s Release signed Bob Mac Capture.app) & Scripts/typecheck-tests.sh (124.26s, PASS 4 targets, scratch cleaned); bob-mac-capture just docs-check (449 passed, 1 skipped in 70.49s, 296 pages, 0 lychee errors). All 13 follow-up triage outcomes in note #3 covered (bob-cli-109.6.1.1 #2 & .4 #1 -> bob-cli-10r; .2 #10 -> bob-cli-10q; .2 #7/#8/#12, .3 #3/#5, .4 #2 -> +1 on bob-cli-10o fixed by 58798b94; .1 #3 & .3 #1 -> superseded capacity misses; .3 #2 -> fixed by 441d8812; bob-cli-109.6 #1 -> bob-cli-109 note #5) plus bob-cli-v4 +1 and bob-cli-rf +1. plan:202612/mac_took_step.md updated to status: done.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-109.6.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.1.land.md) | [bob-cli-109.6.1](bob-cli-109.6.1.md) | 5 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@f8287ad`](https://github.com/bobs-org/bob-mac-capture/commit/f8287adfcfb670b101a9abbbb05fda726e48fa69) | test(capture): sync the Took receipt fixture with Bob’s recorded block role | [bob-cli-109.6.1](bob-cli-109.6.1.md) | 2026-12-17 22:36:59 EST |
| bob-mac-capture | [`bob-mac-capture@96957a8`](https://github.com/bobs-org/bob-mac-capture/commit/96957a81cf0255dd4213edde08a04e78d990b674) | fix(took): guard multi-close batches, mixed previews, and pre-launch identity | [bob-cli-109.6.1](bob-cli-109.6.1.md) | 2026-12-17 23:18:06 EST |
| bob-mac-capture | [`bob-mac-capture@40626ad`](https://github.com/bobs-org/bob-mac-capture/commit/40626ad4c8f01a92ba9c9cb179baa1278a0f6b53) | fix(took): repair deferred badge AX, stale check, and hosted tests | [bob-cli-109.6.1](bob-cli-109.6.1.md) | 2026-12-18 00:05:51 EST |
| bob-mac-capture | [`bob-mac-capture@25a0677`](https://github.com/bobs-org/bob-mac-capture/commit/25a0677aa43c3570ea5ecc62c461650a783828a6) | test(took): check held batch preview and declare fake relation grammar | [bob-cli-109.6.1](bob-cli-109.6.1.md) | 2026-12-18 00:50:18 EST |
| bob-cli--plans | [`bob-cli--plans@051d12b`](https://github.com/bobs-org/bob-cli--plans/commit/051d12bf9191b9a0731884252362030666e370b9) | docs(plans): mark 202612/mac\_took\_step.md done | [bob-cli-109.6.1](bob-cli-109.6.1.md) | 2026-12-18 01:40:13 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-109.6.1.1][1] | Need parent epic DECISIONS, notes, and phase context | 1 |
| read-by | [agent:bob-cli-109.6.1.land][2] | Recheck landed reviews and all triage outcomes before proposing the remaining work | 2 |
| read-by | [agent:bob-cli-109.6.1.land--1][2] | Inspect epic, phase, and known CI issues after macos-ci-check failure | 1 |
| read-by | [agent:bob-cli-109.6.1.land--2][2] | Verify landing requirements and notes for bob-cli-109.6.1 and bob-cli-109.6 | 2 |
| read-by | [agent:bob-cli-109.6.1.land--4][2] | Final verification of closed and open bead states before sase_final submit | 2 |
| read-by | [agent:bob-cli-109.land][3] | Audit child epic 109.6.1 completion and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.6.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.1.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.land.md

<!-- sase:referenced-by:end -->
