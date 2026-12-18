# Bead: bob-cli-109.6.1.4 — Connect the preview and live panel and verify the full close

[Bead Pages](../README.md) / [bob-cli-109.6.1](bob-cli-109.6.1.md) / bob-cli-109.6.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-109.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.md) · **Assignee:** `bob-cli-109.6.1.4` · **Size:** medium
**Created:** 2026-12-17 10:05:50 EST · **Closed:** 2026-12-17 22:05:22 EST
**Plan:** [202612/mac\_took\_step.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/mac_took_step.md)

## Description

panel: activate the preview and modal step together, test through the hosted panel, update protocol and key docs, compare Mac signposts with baseline and verify the integrated Swift tree through exact-SHA CI.

## Notes

[2026-12-17T21:37:55Z · bob-cli-109.6.1.4] PROPOSED FOLLOW-UP: Collect paired Mac signpost samples for one eligible close and an ordinary-draft control — the host had no active roost session, so the available last-24-hour report is unfiltered and cannot establish the required before/after comparison.

[2026-12-18T03:05:12Z · bob-cli-109.6.1.4--2] PROPOSED FOLLOW-UP: Fix the two pre-existing AppKit-hosted caret test failures on macOS 26 CI already tracked by bob-cli-10o (CaptureHashAliasTests/testItemStartBackslashPreservesSeparatedTitleSuffix lines 327/329/330/332 and CaptureTypeExpansionHostedTests/testSeparatedSuffixBackspaceRestoresParkedMarkerCaret lines 316-317, introduced in f9e0fe51) — clean parent runs f5d357d0 (run 50154275781) and 9362f2b9 (run 50165344379) reproduce the exact same 6 assertions, and exact-SHA snapshot 220f56c8fc2e35184ed7f59342417997ffcf9f56 (run 50211179855) passed all 91 CaptureTook* tests while only those 6 bob-cli-10o assertions failed and skipped the post-Test Bundle, Verify plist and signature, Launch smoke test, and Install and reinstall CI steps.

[2026-12-18T03:05:22Z · bob-cli-109.6.1.4--2] Completed bob-cli-109.6.1.4 in bob-mac-capture: replaced the Took preview ledger row in CaptureTaskCompletePresentation, tightened Took lifecycle/focus/key-routing/live-preview submit coordination across CapturePanelModel, CapturePanelView, CapturePanelController, CaptureKeyCommandRouter, and CaptureTookKeyMapper, updated docs/took.md, fixed Tests/Fixtures/took-validate-refused.json for inline raw refusal semantics, added the 11-test CaptureTookHostedPanelTests hosted suite, and added testRawValidationNotApplicableRefusesStaleTookWithoutDanglingMessage in CaptureTookSubmissionTests. Verified locally: Athena portable-check (3487 tests, 1 skipped, 0 failures; CaptureTookTests 23/23), docs-check (449 passed, 1 skipped), check-scripts, swift format lint --strict, Mac scratch ./Scripts/bundle.sh + typecheck-tests (4/4 targets PASS), and isolated bob 0523ef49 CLI close check (gap_note: null already tracked on bob-cli-109.6 note #1). Exact-SHA macOS 26 CI snapshot 220f56c8fc2e35184ed7f59342417997ffcf9f56 (https://github.com/bobs-org/bob-mac-capture/actions/runs/50211179855): Check scripts, Lint Swift formatting, and Build passed; Test executed 6575 tests (1 skipped) with all 91 CaptureTook* tests passing (CaptureTookCardDesignTests 4/4, CaptureTookHostedPanelTests 11/11, CaptureTookKeyMapperTests 6/6, CaptureTookRibbonLayoutTests 7/7, CaptureTookSelectionTests 22/22, CaptureTookSubmissionTests 18/18, CaptureTookTests 23/23) and ONLY the 6 pre-existing bob-cli-10o assertions failing (matching clean parents f5d357d0 run 50154275781 and 9362f2b9 run 50165344379). Preserved note #1 (paired Mac signpost follow-up) and added note #2 (PROPOSED FOLLOW-UP citing bob-cli-10o).

## Dependencies

- **Depends on:** [bob-cli-109.6.1.2](bob-cli-109.6.1.2.md) ✓ · ⧖ 2026-12-17
- **Depends on:** [bob-cli-109.6.1.3](bob-cli-109.6.1.3.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-109.6.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.1.4.md) | [bob-cli-109.6.1.4](bob-cli-109.6.1.4.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@17e4914`](https://github.com/bobs-org/bob-mac-capture/commit/17e4914500ba70c7c7308de34f361ede30a2e17e) | feat(mac-capture): connect Took preview to guarded submit | [bob-cli-109.6.1.4](bob-cli-109.6.1.4.md) | 2026-12-17 16:46:56 EST |
| bob-mac-capture | [`bob-mac-capture@b97b543`](https://github.com/bobs-org/bob-mac-capture/commit/b97b543c8e0eb3b101e0471d022457776a9ee93d) | fix(mac-capture): replace Took preview ledger row and add hosted panel tests | [bob-cli-109.6.1.4](bob-cli-109.6.1.4.md) | 2026-12-17 22:06:33 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-109.6.1.4--2][1] | Verify note #1 preserved, note #2 PROPOSED FOLLOW-UP recorded, and bob-cli-109.6.1.4 closed | 2 |
| read-by | [agent:bob-cli-109.6.1.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-109.6.1.land--2][2] | Verify all four child phases of bob-cli-109.6.1 are closed before preparing final landing | 2 |
| read-by | [agent:bob-cli-109.6.1.land--4][2] | Verify all four child phase details and close evidence for bob-cli-109.6.1 and bob-cli-109.6 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.1.4.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.1.land.md

<!-- sase:referenced-by:end -->
