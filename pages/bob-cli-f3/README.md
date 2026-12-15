# Bead: bob-cli-f3 — bob-mac-capture macOS CI: seven pre-existing XCTests fail on master test runs 027bf44 and 6b94f06 (line-case undo, + separator toggle, task-type retype and t: menu)

[Bead Pages](../README.md) / bob-cli-f3

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ex.land--2` · **Size:** large
**Created:** 2026-10-31 20:57:17 EDT · **Closed:** 2026-11-05 19:55:56 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ee][1] | ee's land note recorded 11 CaptureTaskTypeHostedTests assertion failures on Mac CI 41098433632 as a limitation and never filed a bead; the t: type-marker tests here descend from that work |
| related | [bead:bob-cli-ex][2] | Found by bob-cli-ex's landing-repair snapshot run 41257836794; the repair fixed the compile break that masked these seven and is not their cause |
| related | [bead:bob-cli-fu][3] | Same master Test step; f3 owns the other seven failing hosted tests in run 41435470545 |
| related | [bead:bob-cli-h7][4] | Previous red Mac Test step, resolved by 933091b; verify-and-close it alongside this fix |

_Plus 9 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ee/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ex/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-fu/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-h7/README.md

<!-- sase:links:end -->

## Description

Repo: bob-mac-capture (linked). Master macOS CI ("macOS 26 SwiftPM", Test step) fails seven XCTests that have nothing to do with any in-flight change, so master has no green Test step and the Bundle, Verify plist and signature, Launch smoke test and Install and reinstall steps are skipped on every run.

Failing tests (assertion messages from the 6b94f06 master run 41228541365 and the bob-cli-ex precommit snapshot run 41257836794; identical in both):

- `CaptureEditorLeaderTests.testToggleLineCaseUndoRestoresOriginalLine` (CaptureEditorLeaderTests.swift:49): selection `{5, 0}` is not equal to `{2, 0}` after undo.
- `CapturePanelModelTests.testTaskTypeRetypeMoveKeepsDraftAndUsesEnsureNextAction` (CapturePanelModelTests.swift:4471-4472): got "Ensured Next and created" / "Moved LATER → FIX (created FIX)", expected "Ensured Next and moved" / "Moved LATER → FIX".
- `CaptureSeparatorToggleTests.testPlusAfterCaretIDSwitchesToSubBulletInOneUndoStep` (CaptureSeparatorToggleTests.swift:399-405): got "Do work @file+id", expected "Do work @file^id+". On 027bf44 this same test is still named testPlusAfterCaretProjectNoteMarkerStaysLiteral (renamed by 6b94f06) and fails at line 389.
- `CaptureSeparatorToggleTests.testPlusToggleUndoRestoresLiteralPostKeyDraftOnce` (lines 497-503): got "Do work @file+id", expected "Do work @file:id+".
- `CaptureSeparatorToggleTests.testTypedPlusAsWholeItemOpensActiveTaskPickerThroughKeyIntent` (line 719): footer "Ready", expected "Pick an active task — press Tab to browse".
- `CaptureTaskTypeHostedTests.testBareLeadingTrailingAndChildMarkersOpenTaskTypeMenu` (CaptureTaskTypeHostedTests.swift:17-26): "Condition not met before timeout" on every sub-case (20 s), the t: menu never opens.
- `CaptureTaskTypeHostedTests.testTypedRowDoesNotWriteVisibility` (line 227): XCTAssertFalse failed.

Runs (all Test step failure, same seven tests):

- 41218430244 on master 027bf44 (2026-10-31 16:11Z, "add Ctrl-G U draft line-case toggle").
- 41228541365 on master 6b94f06 (2026-10-31 18:15Z, "seal project notes with @ and paint the project chip").
- 41257836794 on the bob-cli-ex landing-repair precommit snapshot fa3170d, where these seven are the only failures left.
- Master 891fe11 (run 41251130345) fails earlier, at test compile (NotificationServiceTests used a missing blockLink); the bob-cli-ex landing repair fixes that, which is what unmasked these seven.

Not caused by the bob-cli-ex repair: all seven fail on 027bf44, before any bob-cli-ex Mac commit (one of them under its pre-rename name). The repair touches only CaptureCore/CaptureProjectNotePresentation.swift, four test files, fake-bob, three new fixtures, the generator script and two docs.

Origins (suspected from git history only, not bisected): the `+` separator tests arrived in ec3fff5 (standalone agent bp) and the line-case test in 027bf44 (standalone agent bq), both red on their first CI run; the t: / task-type tests belong to the closed type-marker work (bob-cli-ee, bob-cli-ep). bob-cli-ee's land note already recorded "11 assertion failures in CaptureTaskTypeHostedTests" on run 41098433632 (68aa63a) as a limitation and never filed a bead. bob-cli-eo is a different Mac test from the same family. No in-progress epic owns these.

Done when: the Test step passes on a master push (or a precommit snapshot from `Scripts/macos-ci-check`) with all seven tests passing and no assertion weakened or test removed, and the Bundle, Verify plist and signature, Launch smoke test and Install and reinstall steps then run and pass. Fix each root cause separately where they differ (the `+` toggle, line-case undo selection, task-type retype/menu); do not assume one cause.

---

\## CI failure

- **Node:** `BobMacCaptureTests.CaptureEditorLeaderTests/testToggleLineCaseUndoRestoresOriginalLine, BobMacCaptureTests.CapturePanelModelTests/testTaskTypeRetypeMoveKeepsDraftAndUsesEnsureNextAction, BobMacCaptureTests.CaptureSeparatorToggleTests/testPlusAfterCaretIDSwitchesToSubBulletInOneUndoStep, BobMacCaptureTests.CaptureSeparatorToggleTests/testPlusToggleUndoRestoresLiteralPostKeyDraftOnce, BobMacCaptureTests.CaptureSeparatorToggleTests/testTypedPlusAsWholeItemOpensActiveTaskPickerThroughKeyIntent, BobMacCaptureTests.CaptureTaskTypeHostedTests/testBareLeadingTrailingAndChildMarkersOpenTaskTypeMenu, BobMacCaptureTests.CaptureTaskTypeHostedTests/testTypedRowDoesNotWriteVisibility`

Deterministic assertion mismatches, not intermittent: the same seven tests fail in every Test step recorded on three different SHAs (master runs 41218430244 at 027bf44 and 41228541365 at 6b94f06, and precommit snapshot run 41257836794 at fa3170d). A rerun-on-same-tree passed none of them, and the assertion values are identical across runs.

## Notes

[2026-11-01T07:40:59Z · bob-cli-ey.3.1.land--2] Overlap addressed by bob-cli-ey.3.1: the new testTypingAfterAnUnselectedMenuRanksAFreshSelection shares the fake-bob typed-hash parse/completion path with CaptureTaskTypeHostedTests.testBareLeadingTrailingAndChildMarkersOpenTaskTypeMenu and testTypedRowDoesNotWriteVisibility. Fake-bob now serves current-wire parse and completion fixtures for leading, trailing, and child typed markers, including required body/spans/needs, so filtering and menu visibility exercise valid Bob responses. This is the fixture-side overlap only; the other baseline nodes remain, and hosted macOS execution was unavailable (macOS targets unverified).

[2026-11-06T00:55:56Z · bob-cli-h8.land] All named tests pass on bob-mac-capture master run 42123822997 on 3ba25d65 (2026-11-05), checked by the bob-cli-h8 land agent: CaptureEditorLeaderTests.testToggleLineCaseUndoRestoresOriginalLine, CapturePanelModelTests.testTaskTypeRetypeMoveKeepsDraftAndUsesEnsureNextAction, CaptureSeparatorToggleTests.testPlusAfterCaretIDSwitchesToSubBulletInOneUndoStep / testPlusToggleUndoRestoresLiteralPostKeyDraftOnce / testTypedPlusAsWholeItemOpensParentTaskPickerThroughKeyIntent (renamed from ...ActiveTaskPicker...), and CaptureTaskTypeHostedTests.testBareLeadingTrailingAndChildMarkersOpenTaskTypeMenu / testTypedRowDoesNotWriteVisibility. The Test step is still red only for the separate alias/comma/editor cluster tracked on bob-cli-h7.

## +1 Evidence

> **+1** by `bob-cli-ey.3.1.land` · 2026-11-01 01:52:01 EST
> **Observed since:** 2026-11-01 01:45:56 EST
>
> Independent land audit by bob-cli-ey.3.1.land: inspected macOS CI 41260240529 (pre-directive base 91a5d2b) and 41280243768 (menus phase cea18c1), jobs 124711823950 and 124770529844. The seven named nodes still fail with the same line-case selection, plus-toggle undo/footer, task-type retype strings, typed menu timeouts and visibility assertions; base has 19 assertion failures in 3463 tests. No new task: this is the existing report. The directive epic adds distinct accept-and-submit, Open Hint test setup, shelf fixture migration, new filtering-test, and clip-suite path/crash problems; these remain bob-cli-ey.3.1 work. Its new filtering acceptance may repair the overlapping typed-menu fixture defect while preserving this task for remaining baseline nodes. No active epic caused the baseline set: traced their introducing commits to standalone Ctrl-G/plus work and the closed type-marker work, and reviewed active epic scopes. Evidence: https://github.com/bobs-org/bob-mac-capture/actions/runs/41260240529 and https://github.com/bobs-org/bob-mac-capture/actions/runs/41280243768

> **+1** by `bob-cli-f6.land` · 2026-11-01 20:53:57 EST
> **Observed since:** 2026-11-01 20:10:41 EST
>
> bob-cli-f6 landing (bob-cli-f6.land): the same seven XCTests fail on bob-mac-capture master CI run 41332036009 (f4face9, before bob-cli-f6's Mac phases) and run 41348314986 (01c753b, after 28293b2); checked with gh run view --log-failed. bob-cli-f6 added one distinct failure (testKeyRouterJoinsCalendarEventFromBlankDraft) plus a test compile error, which its own landing tale fixes; this baseline set is not caused by bob-cli-f6.

> **+1** by `bob-cli-fe.land` · 2026-11-02 14:03:51 EST
> **Observed since:** 2026-11-02 13:32:26 EST
>
> Independent repro from the bob-cli-fe land agent: bob-mac-capture master macOS CI run 41479052164 on a58e4f0 still fails the same seven nodes: CaptureEditorLeaderTests.testToggleLineCaseUndoRestoresOriginalLine, three CaptureSeparatorToggleTests (testPlusAfterCaretIDSwitchesToSubBulletInOneUndoStep, testPlusToggleUndoRestoresLiteralPostKeyDraftOnce, testTypedPlusAsWholeItemOpensActiveTaskPickerThroughKeyIntent), CaptureTaskTypeHostedTests.testBareLeadingTrailingAndChildMarkersOpenTaskTypeMenu and testTypedRowDoesNotWriteVisibility, and CapturePanelModelTests.testTaskTypeRetypeMoveKeepsDraftAndUsesEnsureNextAction. Evidence: gh run view 41479052164 -R bobs-org/bob-mac-capture --log-failed

> **+1** by `17m--1` · 2026-11-03 15:34:02 EST
> **Observed since:** 2026-11-03 15:23:50 EST
>
> Independent reproduction in macOS 26 SwiftPM run 41709503302 on SHA 788806a7a20989cd0aa20584ad413ef0b2852789: the same seven XCTest nodes still fail with the recorded line-case, separator-toggle, task-type retype, and task-type menu/visibility assertion mismatches. Build and the TODAY badge tests passed.
>
> **References:** file:explicit:b8de9d2e1ad7e25ea841ac15

## References

- file:explicit:b8de9d2e1ad7e25ea841ac15

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-f3: bob-mac-capture macOS CI: seven pre-existing XCTests fail on master test runs 027bf44 and 6b94f06 (line-case undo, + separator toggle, task-type retype and t: menu) [closed]"]
```

## Dependencies

- **Blocks:** [bob-cli-fg](../bob-cli-fg/README.md) ◇ · ⧖ 2026-11-01

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:17m--1][1] | Need its scope to distinguish overlapping failing tests from distinct failures | 1 |
| read-by | [agent:bob-cli-ex.land--2][2] | Verify the new ci bead links and fields before marking ready | 1 |
| read-by | [agent:bob-cli-ey.3.1.land--3][3] | Need the refreshed failure bead page before recording the typed-menu overlap this repair resolved | 2 |
| read-by | [agent:bob-cli-h4.4--5][4] | Check whether the separator-toggle CI failures match this repeated baseline failure | 1 |
| read-by | [agent:bob-cli-h8.land][5] | Check status of task beads the epic was meant to close | 3 |
| read-by | [agent:bob-cli-he.land][6] | Need the candidate report for bob-mac-capture macOS CI hang and failing XCTests | 1 |
| read-by | [agent:research.3b.cdx][7] | Compare active epic scope with high-impact correctness and CI task candidates | 1 |
| read-by | [agent:research.3b.grk][8] | Rank high-impact ready task beads and check overlap with live epics | 1 |
| read-by | [agent:research.3b.mus][9] | research top beads needs high-impact CI and correctness bead details | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.17m.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ex.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ey.3.1.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-h4.4.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-he.land/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.grk/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.mus/README.md

<!-- sase:referenced-by:end -->
