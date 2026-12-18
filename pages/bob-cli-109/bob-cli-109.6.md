# Bead: bob-cli-109.6 — Bob Mac Capture Took step

[Bead Pages](../README.md) / [bob-cli-109](README.md) / bob-cli-109.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9k.plan.md) · **Assignee:** `bob-cli-109.6` · **Size:** large
**Created:** 2026-12-16 15:56:08 EST · **Closed:** 2026-12-18 01:38:34 EST
**Plan:** [202612/took\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/took_card.md)

## Description

took-mac: add the preview row, the in-panel Took step before successor offers, the past_record capability gate, and the single -T submit to bob-mac-capture, with protocol docs, a preview-lane bench, and the exact-SHA macOS CI run watched to green.

## Notes

[2026-12-17T15:04:00Z · bob-cli-109.6] PROPOSED FOLLOW-UP: Restore Gap Note offers after a standalone Took record — at bob-cli 6b290975, src/native/capture/task_complete.rs sets took and leaves pomodoro_start, pomodoro_close and pomodoro_past empty. Those are the only fields gap_note.rs::gestures_from_items reads, so offer_from_batch exits before checking the bracketed gap. Cover an eligible -T record after a noteworthy gap and ensure -T 0 stays silent per the parent design §§5.4 and 6.2.

[2026-12-17T15:05:47Z · bryanbugyi34@gmail.com] NO COMMIT (unexplained): no qualifying commit and no NO_COMMIT_REASON (agent bob-cli-109.6--plan)

[2026-12-18T03:18:15Z · bob-cli-109.6.1.land] PROPOSED FOLLOW-UP: Mac timing exception relayed from bob-cli-109.6.1.1 #2 and bob-cli-109.6.1.4 #1. No live Mac session was available. Track paired eligible and control preview-settled p50/p95 on bob-cli-10r. The 24h unpaired n=4 sample is not acceptance. The NO COMMIT (unexplained) from the planning agent in #2 is accounted for by plan:202612/mac_took_step.md, its four completed implementation phases and the linked Mac commits starting at 98cc6e06. Landing is pending the mixed-close correction.

[2026-12-18T06:39:05Z · bob-cli-109.6.1.land--4] PHASE VERIFICATION (bob-cli-109.6) — Verified plan:202612/took_card.md §§6.2 & 7.6 against committed bob-mac-capture 25a0677aa43c3570ea5ecc62c461650a783828a6 (tree b8baebf3de6b9a95c411f467322055f8148f8261; Took commits 98cc6e06..25a0677a) and closed child epic bob-cli-109.6.1 (plan:202612/mac_took_step.md status: done; all 4 implementation phases bob-cli-109.6.1.1..4 closed done). Verified in source/tests/docs: dry-run preview ledger row & default ghost ribbon in CaptureTaskCompletePresentation.tookSummary plus batch-level suppression and Pending Took deferral in CaptureTookPreviewBlocks/DeferredTookPomodoroBlockView; CaptureTookCard, CaptureTookSelectionState, CaptureTookKeyMapper, and CapturePanelModel.continueSubmit modal step before Pull-In/inbox routing with one-layer Escape/q/Ctrl+[ back-out and draft/client/vault/generation/seed/request invalidation; BobProcessClient.capture same-executable past_record.supported capability proof rechecked at process launch with single -T answer, ordered --expect-past-windows (empty for -T 0), and presentGapNoteOffer chaining; Scripts/generate-took-fixtures.sh + 9 Tests/Fixtures/took-*.json; docs/protocol.md, docs/took.md, docs/keyboard.md, and docs/nav.yml. Exact-SHA green master CI run https://github.com/bobs-org/bob-mac-capture/actions/runs/50235263129 (6582 tests executed, 1 pre-existing skip on bob-cli-10q, 0 failures; all 97 CaptureTook* tests passed + testTookRechecksExecutableIdentityBeforeProcessLaunch; Bundle, Verify plist and signature, Launch smoke test, and Install and reinstall all success), alongside local just check-scripts (bash -n on 19 scripts + 79 Python tests), git diff --check 67e35cf0..25a0677a, and bob-cli-109.6.1.land--2 checks on identical 25a0677a tree (athena just portable-check 3490 tests/1 skip/0 failures, Mac scratch bundle.sh & typecheck-tests.sh PASS 4 targets, bob-mac-capture just docs-check 449 passed/1 skipped). Notes accounted for: deferred paired Mac timing exception tracked on open bob-cli-10r (note #3, no live Mac session available); standalone Gap Note follow-up (note #1) already relayed to outer epic bob-cli-109 note #5; planning NO COMMIT (note #2) accounted for by plan:202612/mac_took_step.md and its 4 closed phases. Left bob-cli-109, bob-cli-10r, bob-cli-10q, bob-cli-10o, bob-cli-v4, bob-cli-rf, and plan:202612/took_card.md open.

## Dependencies

- **Depends on:** [bob-cli-109.3](bob-cli-109.3.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-109.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.md) | [bob-cli-109.6](bob-cli-109.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-109.6.1.4--2][1] | Verify existing notes, parent context, and bob-cli-10o pre-existing test failure tracking before closing bob-cli-109.6.1.4 | 1 |
| read-by | [agent:bob-cli-109.6.1.land][2] | Check the containing phase acceptance criteria and previous notes | 1 |
| read-by | [agent:bob-cli-109.6.1.land--1][2] | Inspect epic, phase, and known CI issues after macos-ci-check failure | 1 |
| read-by | [agent:bob-cli-109.6.1.land--2][2] | Verify landing requirements and notes for bob-cli-109.6.1 and bob-cli-109.6 | 2 |
| read-by | [agent:bob-cli-109.6.1.land--4][2] | Audit bob-cli-109.6.1, bob-cli-109.6, outer epic bob-cli-109, and follow-up/blocker beads before closing bob-cli-109.6.1 and bob-cli-109.6 | 3 |
| read-by | [agent:bob-cli-109.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.1.4.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.1.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.land.md

<!-- sase:referenced-by:end -->
