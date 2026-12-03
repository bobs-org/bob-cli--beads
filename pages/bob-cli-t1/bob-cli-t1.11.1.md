# Bead: bob-cli-t1.11.1 — Narrow CapturePanelModel's keystroke work

[Bead Pages](../README.md) / [bob-cli-t1.11](bob-cli-t1.11.md) / bob-cli-t1.11.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t1.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.md) · **Assignee:** `bob-cli-t1.11.1.land`
**Created:** 2026-12-02 14:06:07 EST
**Plan:** [202612/capture\_main\_actor.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_main_actor.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_main_actor.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_main_actor.md

<!-- sase:links:end -->

## Description

CapturePanelModel updates only the views that consume each keystroke result, keeps exact cached draft text, and prepares completion and picker presentations away from the main actor without changing capture behavior.

## Notes

[2026-12-02T22:49:20Z · hd] MASTER BUILD FIX: bob-mac-capture cde14982 (fix(capture): rename the preview presentation owner so CapturePanelModel compiles) restores the macOS Build that 3cdae5a7 (t1.11.1.2) broke and 2ddcd36d/45bbf532 (t1.11.1.3/.4) kept broken. Exact-SHA run 46987643301: Lint and Build succeeded; the Test list will follow in a later note. Fixes beyond the rename: (1) CapturePanelModel.preview -> previewPresentation (func preview() is unchanged); (2) presentPicker's index autoclosure is now @escaping; (3) taskCatalogIndex/dependencyPickerIndex are now nonisolated; (4) CapturePickerNeedRules.resolve's local needs(_:) shadowed its parameter, so it is renamed has(_:); (5) BlockIDPickerIndex.count was added; (6) the test targets did not compile (PreviewPane(model:) missing preview:, CaptureCompletionCandidate argument order, identityTokenProvider needed @testable import CaptureCore). Neither t1.11.1.2 nor .3 ever compiled on macOS, so the land agent must verify those phases against cde14982 or later.

[2026-12-02T23:33:08Z · hd--1] TEST LIST for bob-mac-capture master cde14982 (preview-owner compile fix). Exact-SHA run 46987643301: Lint ok, Build ok, Test FAILED by a hang. The 20-minute watchdog killed xctest inside CaptureCoreTests.BobProcessClientTests.testCancelledTaskBeforeStartDoesNotBlockTheLane after 318 cases, with no assertion failures before it, and Bundle/smoke/install were skipped. That hang is a t1.9 lane flake, recorded on bob-cli-t1, not a t1.11.1 regression. Same-tree run 46992253716 (hc's macos-ci-check snapshot fd747384, tree identical to cde14982): Lint ok, Build ok, Test FAILED with 54 failures and 5727 passes, no hang; the lane test passed in 0.062s. Known t1.10 leftovers: 6 of 7 still fail; CaptureRelationPanelTests.testRelationCardRenamePreviewKeepsLatest passed this run. NEW: 48 failures that all passed at the last full-Test baseline 6e50efe1 (run 46959246294). 666ebee8 (run cancelled), 3cdae5a7, 2ddcd36d, and 45bbf532 never reached Test, so these only surfaced now. None come from cde14982: no failing suite is in a test file it edited, its needs-to-has helper rename preserves behavior, and its escaping/nonisolated/count edits only make 45bbf532's async design compile. 47 are picker tests, attributed to t1.11.1.4 / 45bbf532: presentPicker now builds the presentation in Task { await presentationWorker.preparePicker(...) }, so assertions made right after a picker opens, or after Command-X, Escape, or accept, see nil picker state, 'Loading ...' footers, or the open prompt. By suite: CapturePanelModelTests 20, CaptureTaskGotoPanelTests 5, CaptureNoteGotoPanelTests 4, CaptureNoteGotoRecentPanelTests 4, CaptureParentTaskPanelTests 3, CaptureRelationPanelTests 3, CaptureAliasTipPanelTests 2, CaptureNoteGotoArchivePanelTests 2, CaptureCaretGotoBrowsePanelTests 1, CaptureRecordPanelTests 1, CaptureTaskCompletePanelTests 1, CaptureTaskLinkPanelTests 1. 1 is non-picker: CaptureRelatedLaneTests.testRapidEditsAreDebouncedAndTheSettingSuppressesTheLane (expected 1 related fetch, got 2), which first fails somewhere in 666ebee8..45bbf532 (t1.11.1.1-.4); not bisected. Master Test stays red until these 48 are fixed; the land agent must not treat them as pre-existing. Full names: 🔒 cde14982-test-failures.txt

## Attachments

- 🔒 cde14982-test-failures.txt · text/plain · 4.34082 KiB (private attachment)

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.11.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.11.1.land/README.md) | [bob-cli-t1.11.1](bob-cli-t1.11.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t1.11.1.3][1] | need parent epic scope and notes | 2 |
| read-by | [agent:bob-cli-t1.11.1.4--7][2] | Review parent epic scope and required phase closure semantics | 1 |
| read-by | [agent:bob-cli-t2.11][3] | Check whether the epic that broke bob-mac-capture master Build is tracking the preview() redeclaration | 1 |
| read-by | [agent:hd][4] | Check status before adding notes citing the mac compile fix cde14982 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.11.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.1.4.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.11.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.hd.md

<!-- sase:referenced-by:end -->
