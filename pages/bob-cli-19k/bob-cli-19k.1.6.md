# Bead: bob-cli-19k.1.6 — Right-click always offers the fixes

[Bead Pages](../README.md) / [bob-cli-19k.1](bob-cli-19k.1.md) / bob-cli-19k.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-19k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-19k.plan.md) · **Assignee:** `bob-cli-19k.1.6` · **Size:** small
**Created:** 2026-12-28 11:37:01 EST · **Closed:** 2026-12-29 01:12:37 EST
**Plan:** [202612/capture\_panel\_spellcheck.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_spellcheck.md)

## Description

menu: in bob-mac-capture, make a right-click on a marked word offer the same fixes and Learn at the top of the macOS menu.

## Notes

[2026-12-29T02:20:19Z · bob-cli-19k.1.6] PROPOSED FOLLOW-UP: Flaky test CaptureCopyTextSequenceTests.testCopiesInReverseOrderWithTheHistoryInterval — uses fixed 8 Task.yield() iterations instead of awaiting completion, so it failed once under CPU load ("[\"third\", \"second\"]" != "[\"third\", \"second\", \"first\"]") during portable-check and passed immediately on rerun on the unchanged tree.

[2026-12-29T02:29:27Z · bob-cli-19k.1.6] Implemented phase menu in bob-mac-capture (uncommitted until macOS CI is green): CaptureSpellingContextMenu (right-click and Control-click detection, TextKit 2 hit-testing without TextKit 1 fallback, deduplicating menu augmentation rewiring native spelling fixes and Learn Spelling), paintedSpellingMarks tracking and applySpellingMenuFix/learnSpellingFromMenu in CapturePanelModel reusing replaceTypo and CaptureSpellingStrip.fixes/caret, mouse monitor wiring and shared applyNativeRewrite with undoSelection in CapturePanelController, CaptureSpellingMenuHostedTests, and docs/capture-panel.md plus docs/spelling.md. Verified locally: just portable-check (4,144 tests, 0 failures, 2 skipped), just docs-check (all gates passed, 450/450 tests), just check-scripts (199 tests, 0 failures), Mac scratch bundle.sh and typecheck-tests.sh (PASS all 4 targets, scratch deleted). Staging Scripts/macos-ci-check through sase monitor next.

[2026-12-29T03:32:24Z · bob-cli-19k.1.6--1] Fixed the two CaptureSpellingMenuHostedTests failures from macOS CI run 52433700368 (testAMenuThatAlreadyHasFixesNeverDuplicatesThemAndUsesTheStripPath and testControlClickOffersFixesAndLearnClearsTheMarkAtOnce). Root cause: NSTextView.menu(for:) temporarily selects the clicked word, which triggers editorSelectionDidChange -> scheduleAnalysis and bumps analysisGeneration past lastAppliedParseGeneration (and restoreEditorSelection also fired before programmaticSelectionOffsetToIgnore was set), so repaintSpelling() returned early via isCurrentReading. Fix: suppress selection callback before restoring selection in learnSpellingFromMenu, skip redundant setSelectedRange when unchanged, and add refreshSpellingMarksAfterMenuLearn to clear learned misspelling underlines (and any closed strip wash) directly from paintedSpellingMarks when lastAppliedParseGeneration was retired ahead of a debounced parse. Re-verified: just portable-check (4,144 tests, 0 failures, 2 skipped), swift format lint clean on touched lines, just check-scripts (199 tests, 0 failures), just docs-check (450/450 tests, all gates passed), and Mac scratch bundle.sh + typecheck-tests.sh (PASS all 4 targets, scratch deleted). Re-staging Scripts/macos-ci-check next.

[2026-12-29T04:31:19Z · bob-cli-19k.1.6--2] PROPOSED FOLLOW-UP: Flaky test BobMacCaptureTests.CaptureRangeSelectionHostedTests.testShiftLeftExtendsRangeWithoutCollapse — failed once at line 55 ("Condition not met before timeout") in bob-mac-capture macOS CI run 52441948868 (Test 2/2, 6,687 tests, 1 failure) after passing in 3.642s in run 52433700368 on an unrelated spelling-menu change. Root cause: after editor.insertText("=#fo") settles, the test calls editor.setSelectedRange(end) and sleeps 200ms without awaiting the selection-triggered analysis; if that fake-bob capture-parse writes argv=capture-parse to recordURL within 200ms but finishes after 200ms, parsesBefore already counts it while analysisLead.isUsed is still false, so step 1 moveLeftAndModifySelection hits takeOverAnalysisLead(for:) (commit a6bb21ca) and reuses the in-flight lead without spawning a new capture-parse. Steps 1-3 selectedRange assertions and steps 2-3 parse waits all passed right after step 1 timed out (13.822s total).

[2026-12-29T04:31:21Z · bob-cli-19k.1.6--2] macOS CI run 52441948868 verified the menu Learn repaint fix: all 10 CaptureSpellingMenuHostedTests passed, along with scripts, Build, Test (1/2), Lint Swift formatting, Bundle, Verify plist and signature, Launch smoke test, and Install and reinstall. Test (2/2) failed only on the unrelated pre-existing flake CaptureRangeSelectionHostedTests.testShiftLeftExtendsRangeWithoutCollapse (recorded above as PROPOSED FOLLOW-UP). Re-staging Scripts/macos-ci-check on the unchanged bob-mac-capture tree before landing.

[2026-12-29T05:43:53Z · bob-cli-19k.1.6--3] Pre-landing macOS CI passed on bob-mac-capture: run 52449613788 (https://github.com/bobs-org/bob-mac-capture/actions/runs/52449613788) — scripts passed (199 tests, 0 failures); macos passed: Build, Test (1/2) (1,127 tests, 0 failures), Test (2/2) (6,687 tests, 0 failures, 2 skipped, including all 10 CaptureSpellingMenuHostedTests), Compare shards (all 7,814 discovered tests ran exactly once), Combine/Upload render fixtures, Lint Swift formatting, Bundle, Verify plist and signature, Launch smoke test, and Install and reinstall. Confirmed bob-mac-capture working tree has only the 8 intended phase menu files (6 modified, 2 new) and bob-cli is clean. Staging Scripts/macos-ci-check --landed and submitting /sase_final to land bob-mac-capture (keeping bob-cli-19k.1.6 open until --landed confirms).

[2026-12-29T06:12:37Z · bob-cli-19k.1.6--4] Verified landed macOS CI for phase menu in bob-mac-capture: commit c3fe8f1403ba6940c07f9a0fa93487e0754b9b34 ('feat(capture): offer spelling fixes and Learn on right-click', tree d29b0bccb8bfd06305cfd7eca14f642bcd7be44e) is pushed on origin/master. Scripts/macos-ci-check --landed exited 0 in 7s (monitor ndt4v060t0me), matching verified green pre-landing CI run 52449613788 (https://github.com/bobs-org/bob-mac-capture/actions/runs/52449613788, snapshot 558d4f15a420df649ceb97c42c30ef2bef37f1c9, identical tree d29b0bccb8bfd06305cfd7eca14f642bcd7be44e): scripts passed (199 tests, 0 failures); macos passed Build, Test (1/2) (1,127 tests, 0 failures), Test (2/2) (6,687 tests, 0 failures, 2 skipped, including all 10 CaptureSpellingMenuHostedTests), Compare shards (7,814/7,814), Combine/Upload render fixtures, Lint Swift formatting, Bundle, Verify plist and signature, Launch smoke test, and Install and reinstall. Master push run 52458934494 is also in progress (scripts, Build, and Test 1/2 already green). Ran 'sase bead epic-symbols bob-cli-19k.1.6' (no --epic-symbol entries).

## Dependencies

- **Depends on:** [bob-cli-19k.1.5](bob-cli-19k.1.5.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-19k.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-19k.1.6.md) | [bob-cli-19k.1.6](bob-cli-19k.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@c3fe8f1`](https://github.com/bobs-org/bob-mac-capture/commit/c3fe8f1403ba6940c07f9a0fa93487e0754b9b34) | feat(capture): offer spelling fixes and Learn on right-click | [bob-cli-19k.1.6](bob-cli-19k.1.6.md) | 2026-12-29 00:45:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19k.1.6--3][1] | Inspect phase menu bead before recording green macOS CI and landing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-19k.1.6.md

<!-- sase:referenced-by:end -->
