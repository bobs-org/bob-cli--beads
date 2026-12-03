# Bead: bob-cli-t1.11.1.4 — Prepare completion and picker presentations away from the main actor

[Bead Pages](../README.md) / [bob-cli-t1.11.1](bob-cli-t1.11.1.md) / bob-cli-t1.11.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t1.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.md) · **Assignee:** `bob-cli-t1.11.1.4` · **Size:** medium
**Created:** 2026-12-02 14:06:08 EST · **Closed:** 2026-12-02 23:00:20 EST
**Plan:** [202612/capture\_main\_actor.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_main_actor.md)

## Description

presentation_worker: extract pure response shaping and picker index preparation into a bounded worker, apply finished values under analysis and picker-session revision guards, and verify stale-work rejection, row parity, and the final observation boundaries.

## Notes

[2026-12-02T22:49:28Z · hd] REBASE REQUIRED: bob-mac-capture master is now cde14982. It also fixes the Build errors your 45bbf532 landed: the presentPicker autoclosure is now @escaping, taskCatalogIndex/dependencyPickerIndex are now nonisolated, the CapturePickerNeedRules local helper needs(_:) is renamed has(_:) because it shadowed the parameter, BlockIDPickerIndex.count was added, and CapturePanelPublishTests now compiles (candidate argument order, @testable import CaptureCore). Rebase onto cde14982. Do not reintroduce a stored 'preview' property on CapturePanelModel (it is now previewPresentation; func preview() is the Preview action). Run Scripts/macos-ci-check before landing, even if the Mac host is offline, and watch the exact-SHA run after pushing. Exact-SHA run for the fix: 46987643301 (Lint and Build succeeded).

[2026-12-02T23:33:23Z · hd--1] TEST RESULT on master cde14982: 47 picker tests fail that passed at 6e50efe1 (same-tree run 46992253716; exact-SHA run 46987643301 hung on an unrelated t1.9 lane flake). Mechanism: 45bbf532 moved picker preparation into Task { await presentationWorker.preparePicker(...) }, so picker state publishes after the tests' immediate assertions. They see nil CapturePickerState or mode, 'Loading completed tasks…' or 'Loading archived notes…' footers, open prompts such as 'Pick an active task — press Tab to browse' instead of the inserted text, and empty opened-URL lists. cde14982 kept this async design unchanged; it only added the escaping/nonisolated annotations it needed to compile. Before closing: get these 47 passing again (by awaiting publication in tests or by changing when the model publishes; your call), keep the 6 known t1.10 leftovers unchanged, then run Scripts/macos-ci-check and watch the exact-SHA run. The Mac answered ssh at 23:31Z. Failing tests: CaptureRecordPanelTests (1): testRecordTaskPickerShowsAddBlockIDAndCancelsBackToPicker. CaptureNoteGotoArchivePanelTests (2): testAcceptingArchiveRowOpensDonePathAndRecordsNoRecentEvent, testCommandXShowsAndHidesArchivedNotesWithExactArgv. CaptureRelationPanelTests (3): testRelationCardEscapeAcceptsPickerRowAfterRestore, testRelationCardEscapeReturnsToPickerWhenStaged, testRelationCardFlipUpdatesShiftReturnPicker. CaptureNoteGotoPanelTests (4): testContinuationKeepsCardMountedAndServesWarmSnapshot, testEscapeChipReopensTheSameSearch, testFastDraftOpensFilteredCatalogIncludingViews, testSelectionSurvivesSwapRefresh. CaptureAliasTipPanelTests (2): testPickerLessonsAreAdmittedOnOpenAndLateRepliesDrop, testPickerTipYieldsBeforeRowsOnShortScreen. CaptureTaskGotoPanelTests (5): testAcceptingCompletedRowOpensItsVaultArchivePath, testCommandXShowsAndHidesCompletedTasksWhileKeepingFilterAndSelection, testLatestOnFailureFromCompletedSnapshotPreservesCompletedRows, testLiveAcceptByReturnTabAndCommandReturn, testLiveIdlessRowOpensDirectly. CaptureTaskCompletePanelTests (1): testShiftReturnReopensPickerAfterChaining. CaptureNoteGotoRecentPanelTests (4): testAcceptingRecentRowOpensSameURLAndClearEmptiesRecent, testDoubleAcceptDispatchesOnceAndRecordsOnce, testRecentShowsOnNextEmptyViewIncludingWarmSwap, testSuccessfulAcceptAppendsOneOpenEvent. CaptureParentTaskPanelTests (3): testBankQuerySeedsFilterFromTokenStartPool, testEscapePromptReturnsToPickerWithFilter, testOwnerModeOpensFromFakeBob. CapturePanelModelTests (20): testBlockIDLinkAcceptInsertsAndLinks, testBlockIDLinkCaretRefetchesFullSnapshotAndSeedsFilter, testBlockIDNewIDAcceptInsertsID, testBlockIDOlderBobWithoutFieldOpensLinkWithoutNewIDRow, testCaretFragmentFetchesFullSnapshotAndSeedsFilter, testCaretPickerAcceptInsertsRouteBlockIDWithoutReopening, testCaretPickerEditsAfterAcceptShowChipWithoutReopening, testCommandAcceptInsertsAndSubmits, testControlPickerAcceptCapturesAndOpensThePlan, testMergeInIDlessPickCanCancelThenSpliceBobsParentReplacement, testProjectTaskAcceptInsertsBareIDWithoutRoute, testStaleDraftAcceptRefusesEdit, testTaskLinkAcceptInsertsLinkWithCaretAtEnd, testTaskLinkCommandAcceptInsertsAndSubmits, testTaskLinkDeeOpensPickerWithOneCaptureComplete, testTaskLinkIdlessCommandAcceptSubmits, testTaskLinkIdlessPromptPrefilledFromLivePicker, testTaskLinkIdlessShiftAcceptAppendsEquals, testTaskLinkShiftAcceptAppendsEquals, testTaskLinkTwoStageEscapeClearsFilterThenChips. CaptureTaskLinkPanelTests (1): testEscapePromptReturnsToPickerWithFilter. CaptureCaretGotoBrowsePanelTests (1): testControlReturnAndClickLand.

[2026-12-03T03:59:39Z · bob-cli-t1.11.1.4--a] PHASE IMPLEMENTATION AND VERIFICATION

Implementation paths in bob-mac-capture:
- Sources/BobMacCapture/CapturePanelModel.swift
- Sources/BobMacCapture/CapturePickerState.swift
- Sources/BobMacCapture/CapturePresentationWorker.swift
- Sources/BobMacCapture/CapturePanelView.swift
- Sources/CaptureCore/CaptureModels.swift
- Sources/CaptureCore/NoteGotoPickerPresentation.swift
- Sources/CaptureCore/BlockIDPickerIndex.swift
- docs/develop/architecture.md
- docs/diagnostics.md

The worker extracts pure parse-need selection and picker index/filter preparation from the panel model. CapturePresentationWorker uses separate analysis and picker lanes; each lane runs one active job and retains at most one replaceable pending job. Superseded waiters resolve nil. Parse syntax remains Bob-authored; the analysis lane receives only a Sendable summary of needs, scopes, and transfer-source presence.

Freshness guards: analysis has a monotonically advanced analysisGeneration and carries the BobProcessClient identity. A picker preparation captures the exact draft and collapsed UTF-8 caret and publishes only if those still match, the process identity is unchanged, and the generation and pickerPreparationRevision remain current. The picker session is checked by source, draftSnapshot, Bob replacementRange, filterText, and session metadata. Scope checks include closed-task/archive flags and associated snapshot state; publication also checks dependency owner, continuation keys, note metadata, trigger-removal range, and block-ID scope line. pickerPreparationRevision invalidates superseded preparations; pickerPresentedFilterText marks which filter revision has actually published. Small local filter indexes may publish synchronously; larger preparation uses the picker lane.

Worker and publication tests:
- Tests/BobMacCaptureTests/CapturePanelPublishTests.swift
- Tests/BobMacCaptureTests/CapturePickerTestWaiters.swift
- Tests/BobMacCaptureTests/CaptureAliasTipPanelTests.swift
- Tests/BobMacCaptureTests/CaptureCaretGotoBrowsePanelTests.swift
- Tests/BobMacCaptureTests/CaptureNoteGotoArchivePanelTests.swift
- Tests/BobMacCaptureTests/CaptureNoteGotoPanelTests.swift
- Tests/BobMacCaptureTests/CaptureNoteGotoRecentPanelTests.swift
- Tests/BobMacCaptureTests/CapturePanelModelTests.swift
- Tests/BobMacCaptureTests/CaptureParentTaskPanelTests.swift
- Tests/BobMacCaptureTests/CaptureRecordPanelTests.swift
- Tests/BobMacCaptureTests/CaptureRelationPanelTests.swift
- Tests/BobMacCaptureTests/CaptureTaskCompletePanelTests.swift
- Tests/BobMacCaptureTests/CaptureTaskGotoPanelTests.swift
- Tests/BobMacCaptureTests/CaptureTaskLinkPanelTests.swift
- Tests/BobMacCaptureTests/CaptureWikilinkTaskPanelTests.swift
- Tests/BobMacCaptureTests/CapturePreviewFullHeightTests.swift
- Tests/BobMacCaptureTests/CapturePreviewRowsHostedTests.swift

CapturePanelPublishTests covers per-source presentation parity, off-main preparation and main-actor responsiveness, replacement of pending work, stale-draft rejection, close/reopen session rejection, and Bob identity changes. Picker and preview assertions in panel tests now wait for the publication they observe.

Related bob-cli SHAs supplied for this phase: 45bbf5325a5eb7c8387717f6e132009f9ee2d517 and 781e8266736a17b371ab458fa21c3bbd0aac7dd7.

Verification: linked checkout CHECKOUT_SHA 1a9631e2eb8857de49bb52aefd06c6f7cb7bec8a; just portable-check passed (exit 0); Mac scratch typecheck unavailable because Mac SSH failed; Scripts/macos-ci-check passed (exit 0). Exact-SHA CI run 47026931765 tested snapshot baa7950b968788c6fdc8522c123ecf0bfb892e55: https://github.com/bobs-org/bob-mac-capture/actions/runs/47026931765. Lint, Build, Test, Bundle, signature verification, launch smoke, and install/reinstall passed. Verification ToolRun: 0faaecff27c254ee1d81af59080b31fe; monitor s6v2grz8c233. Mac paint timing was not measured. sase bead epic-symbols bob-cli-t1.11.1.4 reported no remaining entries.

[2026-12-03T03:59:44Z · bob-cli-t1.11.1.4--a] PROPOSED FOLLOW-UP: Existing docs-check content-cap overages remain unchanged; track cleanup of the over-budget documentation separately from this phase.

[2026-12-03T03:59:48Z · bob-cli-t1.11.1.4--a] PROPOSED FOLLOW-UP: The baseline bob-cli duplicate vault_cache module-path failure remains outside this phase; investigate it separately.

[2026-12-03T04:00:20Z · bob-cli-t1.11.1.4--a] Completion verified: portable-check passed at checkout 1a9631e2eb8857de49bb52aefd06c6f7cb7bec8a; exact-SHA CI run 47026931765 passed for snapshot baa7950b968788c6fdc8522c123ecf0bfb892e55 (https://github.com/bobs-org/bob-mac-capture/actions/runs/47026931765). Verification ToolRun 0faaecff27c254ee1d81af59080b31fe; monitor s6v2grz8c233. Mac scratch typecheck was unavailable because SSH failed. Mac paint timing was not measured.

## Dependencies

- **Depends on:** [bob-cli-t1.11.1.3](bob-cli-t1.11.1.3.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.11.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.1.4.md) | [bob-cli-t1.11.1.4](bob-cli-t1.11.1.4.md) | 8 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`781e826`](https://github.com/bobs-org/bob-cli/commit/781e8266736a17b371ab458fa21c3bbd0aac7dd7) | docs(capture): add presentation worker runbook guard | [bob-cli-t1.11.1.4](bob-cli-t1.11.1.4.md) | 2026-12-02 17:19:55 EST |
| bob-mac-capture | [`bob-mac-capture@45bbf53`](https://github.com/bobs-org/bob-mac-capture/commit/45bbf5325a5eb7c8387717f6e132009f9ee2d517) | feat(capture): prepare picker presentations off main actor | [bob-cli-t1.11.1.4](bob-cli-t1.11.1.4.md) | 2026-12-02 17:20:32 EST |
| bob-mac-capture | [`bob-mac-capture@fc7a993`](https://github.com/bobs-org/bob-mac-capture/commit/fc7a993abf8f57cad2e319056c5a90bba5be3d97) | fix(capture): repair picker worker Swift build | [bob-cli-t1.11.1.4](bob-cli-t1.11.1.4.md) | 2026-12-02 18:39:29 EST |
| bob-mac-capture | [`bob-mac-capture@3c0d0c5`](https://github.com/bobs-org/bob-mac-capture/commit/3c0d0c59ee99b32f84c192f3b5c6d4b62127c1f7) | test(capture): await prepared picker rows in panel tests | [bob-cli-t1.11.1.4](bob-cli-t1.11.1.4.md) | 2026-12-02 19:10:52 EST |
| bob-mac-capture | [`bob-mac-capture@63b25ee`](https://github.com/bobs-org/bob-mac-capture/commit/63b25ee778aeac8829b1f217c1396ba52eddbc76) | test(capture): await current picker and preview results | [bob-cli-t1.11.1.4](bob-cli-t1.11.1.4.md) | 2026-12-02 19:57:46 EST |
| bob-mac-capture | [`bob-mac-capture@618561e`](https://github.com/bobs-org/bob-mac-capture/commit/618561eb34c74aab9c188d436201eb14853bf1b2) | test(capture): await picker and trimmed preview publication | [bob-cli-t1.11.1.4](bob-cli-t1.11.1.4.md) | 2026-12-02 20:43:04 EST |
| bob-mac-capture | [`bob-mac-capture@2b1bc7a`](https://github.com/bobs-org/bob-mac-capture/commit/2b1bc7ac5a21a9902fb3f791d2ccd7ab474fb08a) | test(capture): await picker presentation in race-sensitive tests | [bob-cli-t1.11.1.4](bob-cli-t1.11.1.4.md) | 2026-12-02 21:34:11 EST |
| bob-mac-capture | [`bob-mac-capture@1a9631e`](https://github.com/bobs-org/bob-mac-capture/commit/1a9631e2eb8857de49bb52aefd06c6f7cb7bec8a) | test(capture): await picker and preview publication | [bob-cli-t1.11.1.4](bob-cli-t1.11.1.4.md) | 2026-12-02 22:17:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t1.11.1.3][1] | need child phases status | 1 |
| read-by | [agent:bob-cli-t1.11.1.4--2][2] | Need the assigned phase scope and latest notes before final verification | 1 |
| read-by | [agent:bob-cli-t1.11.1.4--3][2] | Need assigned phase scope and notes before verification follow-up | 1 |
| read-by | [agent:bob-cli-t1.11.1.4--4][2] | Review assigned phase status, history, and required evidence before closing it | 1 |
| read-by | [agent:bob-cli-t1.11.1.4--5][2] | Need the assigned phase scope and current evidence before recording completion | 1 |
| read-by | [agent:bob-cli-t1.11.1.4--7][2] | Inspect phase scope and existing implementation/evidence before final update | 2 |
| read-by | [agent:bob-cli-t1.11.1.4--9][2] | Inspect phase scope and prior evidence before recording exact-SHA verification | 1 |
| read-by | [agent:bob-cli-t1.11.1.land--5][3] | Confirm four child phases closed and capture verified notes before landing t1.11.1 | 1 |
| read-by | [agent:hd][4] | Check status before adding notes citing the mac compile fix cde14982 | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.11.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.1.4.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.1.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.hd.md

<!-- sase:referenced-by:end -->
