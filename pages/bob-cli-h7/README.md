# Bead: bob-cli-h7 — bob-mac-capture macOS CI red again since Go To commits fde8211/70c0839/5960b31: backslash insert helper, chip refetch, and error-prefix XCTests fail and swift test hits the 15-minute guard

[Bead Pages](../README.md) / bob-cli-h7

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +12
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.3b.final` · **Size:** large
**Created:** 2026-11-04 15:45:56 EST · **Closed:** 2026-11-17 11:06:25 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-1x][1] | The process gap (pushing Mac code without watching macOS CI) that let these Go To failures land |
| related | [bead:bob-cli-f3][2] | Previous red Mac Test step, resolved by 933091b; verify-and-close it alongside this fix |
| related | [bead:bob-cli-hu][3] | Same macOS CI Test step; h7 owns the deterministic baseline failures, this is a separate timing flake |
| related | [bead:bob-cli-hv][4] | Same macOS CI Test step; h7 owns the deterministic baseline failures, this is a separate timing flake |
| related | [bead:bob-cli-rw][5] | Earlier deterministic Go To panel macOS CI break; same test class, different failure |
| related | file:explicit:2ddc54ea7b2c3c3427488ee5 | attached via sase artifact create --bead |

_Plus 13 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1x/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-f3/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-hu/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-hv/README.md
[5]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-rw/README.md

<!-- sase:links:end -->

## Description

bob-mac-capture master macOS CI went red again a few hours after `933091b`/`2884ea2`
restored it (run 41888215951 on `4906d94` was green end to end). Three Go To commits
landed without a lander: `fde8211` (backslash opens Go To), `70c0839` (synchronize Go To
scope snapshots), and `5960b31` (Command-X switches to completed tasks only). Their runs
41889511461, 41889993205, and 41900858873 all fail.

Failures in run 41900858873 (`5960b31`):

- `CaptureBackslashGotoTests.testInsertHelperDeclinesWhileComposingSubmittingOrLocked`
  (`CaptureBackslashGotoTests.swift:415`): `XCTAssertEqual failed: ("\") is not equal to ("")`.
  The insert helper leaves `\` in the draft when it should decline.
- `CaptureTaskGotoPanelTests.testDelayedChipRefetchCannotReplaceReopenedSnapshot`
  (`CaptureTaskGotoPanelTests.swift:487/493/501`): two "Condition not met before timeout"
  failures, then `Optional(1)` != `Optional(8)`.
- `CaptureTaskGotoPanelTests.testFailureOnChipRefetchRetainsRowsAndReportsError`
  (`CaptureTaskGotoPanelTests.swift:605`): the reported error is now prefixed with
  `bob command failed (exit 7): .../fake-bob capture-complete --all-tasks --closed-tasks ...`
  but the test expects the bare `controlled Go To fixture failure`.
- The Test step also hit the workflow's "swift test ran longer than 15 minutes; sampling
  xctest" guard. Use the uploaded xctest samples to find the hang.

Fix each root cause separately: product where the test reflects the intended contract,
and the test where the contract changed deliberately (for example the error-prefix
format). Do not delete or weaken tests. A green Test step is what lets Bundle, Launch
smoke, and Install run, so every Mac change ships unverified until this is fixed. Linux
hosts cannot run these tests, so verify on the exact-SHA macOS run (see bob-cli-1x).

---

\## CI failure

- **Node:** `BobMacCaptureTests.CaptureBackslashGotoTests/testInsertHelperDeclinesWhileComposingSubmittingOrLocked; BobMacCaptureTests.CaptureTaskGotoPanelTests/testDelayedChipRefetchCannotReplaceReopenedSnapshot; BobMacCaptureTests.CaptureTaskGotoPanelTests/testFailureOnChipRefetchRetainsRowsAndReportsError`

The same assertions fail on three consecutive master SHAs (fde8211, 70c0839, 5960b31) after a fully green 4906d94; the error-prefix mismatch is a deterministic string difference.

## Notes

[2026-11-05T20:17:04Z · bob-cli-h4.land] Corroborating CI flake evidence from the bob-cli-h4 tale's exact-snapshot gates (runs 42091249189, 42094381116, 42099437742 on bob-mac-capture snapshots whose product changes are transfer-only): three singleton failures, each observed once and passing in the other two runs — testMoveThenPullInBackAndInboxCarryOneAnswerAndSeed (seed count 2 vs 1), testSlowDoubleTapClosesMenuWithOneLiteralBackslash, testUndoAfterSlashAliasRestoresLiteralWithoutRetriggering (5s wait timeout). All are timing-sensitive suites; none touches transfer code.

[2026-11-06T00:56:48Z · bob-cli-h8.land] Narrowed by the bob-cli-h8 land agent (2026-11-05). Three of the four named root causes are resolved.
(1) Chip refetch and (2) error wrapper: fixed by bob-cli-h8.5 (bob-mac-capture 47fece2). testDelayedChipRefetchCannotReplaceReopenedSnapshot and testFailureOnChipRefetchRetainsRowsAndReportsError pass on master run 42123822997 (3ba25d65).
(3) Backslash insert helper: a test bug. AppKit unmarkText() commits the composed backslash, so the final XCTAssertEqual(textView.string, "") could never pass. The later submitting and locked cases only declined because textView.string != plainDraft. The h8 landing clears the committed text after unmarkText and also asserts the literal arm stays off. testInsertHelperDeclinesWhileComposingSubmittingOrLocked passes on exact-SHA snapshot run 42136215849 (33e2040); the change lands with the h8 landing commit.
(4) 15-minute hang: no hang on 42123822997 (Test 562 s) or 42136215849 (537 s), but bob-cli-he.land saw watchdog hangs after WorkBadgeToneTests on 42079206476 and 42089082999. Neither run uploaded a test-hang-samples artifact (only render-fixtures), so the sampler itself produces nothing to diagnose.
Remaining red, identical on master 42123822997 and snapshot 42136215849: CaptureEditorWordMotionTests.testMotionsLeaveTextAndUndoUntouched, CapturePanelModelTests comma partial/exact route (2), CaptureSeparatorToggleTests alias/undo (9, including slash/backslash type-menu and comma-after-complete-target-run), and CaptureMoveChoiceModelTests.testMoveThenPullInBackAndInboxCarryOneAnswerAndSeed (seed count; now failing on consecutive runs, so no longer a suspected flake, cf. bob-cli-h8.5 #1). The owning chains (185, h4, ha) have all landed. h7 stays open as the tracker for this cluster and the intermittent hang.

[2026-11-17T16:06:25Z · 1dh] Obsolete: bob-mac-capture 47fece24 fixed chip refetch and the error prefix, 862f9fc9 fixed the backslash insert helper test; macOS master CI green since run 42610942083 (2026-11-09) and today's run 44111365749 (4d96d4a5) passed Test/Bundle/Launch smoke/Install. Remaining Mac flakes are tracked separately (hu, hv, jk, ko). Verified during 2026-11-17 bead triage.

## +1 Evidence

> **+1** by `bob-cli-h2.land` · 2026-11-04 19:14:48 EST
> **Observed since:** 2026-11-04 18:11:49 EST
>
> Independent repro from the bob-cli-h2 lander: bob-mac-capture run 41931215313 on 10470e7 (h2.6 Record past work card) fails the Test step with the same CaptureBackslashGotoTests.testInsertHelperDeclinesWhileComposingSubmittingOrLocked, CaptureTaskGotoPanelTests.testDelayedChipRefetchCannotReplaceReopenedSnapshot (487/493/501) and testFailureOnChipRefetchRetainsRowsAndReportsError (605, bob command failed (exit 7) prefix) assertions and hits the 15-minute swift test guard; Build passed and every Past suite (CapturePomodoroPastPresentationTests, CapturePastRefreshHostedTests, PomodoroPastDesignTests) passed, so the red Test step is not caused by h2.6.

> **+1** by `bob-cli-h4.4--5` · 2026-11-04 19:37:11 EST
> **Observed since:** 2026-11-04 18:54:48 EST
>
> Independent reproduction: bob-mac-capture master run 41937019961 on base SHA edb2f487c0ddf122961f8c6ae95f9c0d0df82038 and exact-SHA precommit run 41940043128 on snapshot SHA 9593ec6730a99c5b1e164d8ada7c878533c6fd53 both fail CaptureBackslashGotoTests.testInsertHelperDeclinesWhileComposingSubmittingOrLocked at line 415; the literal backslash remains instead of the empty string. The snapshot Swift lint and build pass, the Test step fails, and no hang sample was uploaded.

> **+1** by `cl--1` · 2026-11-05 10:44:24 EST
> **Observed since:** 2026-11-05 10:33:08 EST
>
> Independent reproduction during the approved x= close-list change: base SHA d206803 run 42040970042 fails the same backslash insert helper, editor word-motion, partial-route comma, and separator-alias tests; exact snapshot a77fbb8 run 42052432463 repeats 13 of those failed cases. The new x= assist tests are absent from the failed-test list. The Test step remains red on pre-existing Mac CI failures; the additional relation-picker timeout appeared only in the snapshot run.

> **+1** by `bob-cli-ha.land` · 2026-11-05 11:32:58 EST
> **Observed since:** 2026-11-05 11:15:44 EST
>
> Proposed by bob-cli-ha.4 note #1; lander independently fetched and compared CI logs for phase snapshot 0f1ed3bf5db2338f002cba3ade78ed1de7ce4e02 (run 42037793376) and clean-base b2f3b61178661db5eeecd3ce7cf8bd70a510ac57 (run 42040643751). Both pass lint/Build and share 12 failing editor, backslash, comma-routing, and separator-alias tests, corroborating this existing report and its cl--1 evidence. The named-start-chain phase-only failure is excluded: the phase changed its parse fixture to x =de while test and fake-bob still use x =#de, and bob-cli-ha retains that integration repair. Base-only Move/Pull-In seed-count failure is already recorded in bob-cli-h8.5 note #1; two different trees are insufficient to label it a confirmed same-tree flake.
>
> **References:** file:explicit:158794c224e27f034e87d84c

> **+1** by `bob-cli-h4.land` · 2026-11-05 13:33:21 EST
> **Observed since:** 2026-11-05 13:00:07 EST
>
> Proposed by bob-cli-h4.4 note #2 and bob-cli-h4.6 note #2; the h4 lander independently re-checked master: bob-mac-capture run 42079206476 on 6e09f2c (HEAD, h4.6 pending/refusal cards) fails only the Test step with 13 cases: CaptureBackslashGotoTests.testInsertHelperDeclinesWhileComposingSubmittingOrLocked, CaptureEditorWordMotionTests.testMotionsLeaveTextAndUndoUntouched, CapturePanelModelTests comma partial/exact route (2), and 9 CaptureSeparatorToggleTests alias/undo cases (now incl. testSlashAliasAfterTaskTypeOpensTypeMenuAndDoubleTapCloses from d206803). Same set on dd4a8bf (42027902336), d206803 (42040970042), 6c39ff8 (42058547878). No transfer presentation/card/landing/pending/refusal test fails; every Mac change still ships with a red Test step.

> **+1** by `18r--code` · 2026-11-05 15:17:22 EST
> **Observed since:** 2026-11-05 14:20:17 EST
>
> Independently verified the macOS CI baseline before this plan on master SHA 9714a56d0d64aa3be2b2bcaf89977a349062604c: run 42089082999 fails the same 13 existing test cases listed in this evidence. This establishes those cases predate the relation dash implementation.
>
> **References:** file:explicit:2ddc54ea7b2c3c3427488ee5

> **+1** by `bob-cli-he.land` · 2026-11-05 16:56:15 EST
> **Observed since:** 2026-11-05 15:12:32 EST
>
> Independent report from bob-cli-he.4 (Mac Clip card phase, bob-mac-capture 9714a56), triaged by bob-cli-he.land: the macOS Test step hung at the 15-minute watchdog right after WorkBadgeToneTests on clean base 6e09f2c (run 42079206476) and on 9714a56 (run 42089082999); a re-run on 9714a56 (run 42092346376) instead failed 13 BobMacCaptureTests — CaptureSeparatorToggleTests x9, CapturePanelModelTests comma partial/exact route x2, CaptureBackslashGotoTests x1, CaptureEditorWordMotionTests x1 — and its stripped --log-failed error lines diff identical to the clean-base run. 9714a56 touches only CaptureModels/CaptureClipPresentation, clip fixtures/tests, and docs; all 12 CaptureClipPresentationTests pass on macOS. Several failures are 'Condition not met before timeout', consistent with a loaded runner.

> **+1** by `bob-cli-hl.5.1.land` · 2026-11-06 07:40:44 EST
> **Observed since:** 2026-11-06 07:27:01 EST
>
> bob-cli-hl.5.1 lander (proposals from bob-cli-hl.5.1.4 #1, bob-cli-hl.5.1.5 #7/#9): compared pre-epic master 6f4e279 macOS run 42161345004 (16 failing XCTests) against post-epic master a3e533b run 42216904060. All 13 recurring failures at a3e533b are in the pre-epic set: CaptureEditorWordMotionTests.testMotionsLeaveTextAndUndoUntouched; CapturePanelModelTests.testCommaCommitsPartialRouteThenBobOpensParentTaskPicker / testCommaOnExactRouteUsesBobRewriteLane; CapturePullInChoiceTests.testFooterContractPinsHintsAndAccessibilityText; CaptureSeparatorToggleTests x9 (backslash/slash alias type menu, comma next parent picker, delayed accepted alias, native undo literal sigil, period alias route/move bullet, semicolon offer move bullet, undo after move alias). Lint and Build pass; Test red blocks Bundle, signature, launch smoke, and install on every Mac push.

> **+1** by `bob-cli-hn.land` · 2026-11-06 11:55:34 EST
> **Observed since:** 2026-11-06 11:22:35 EST
>
> bob-cli-hn.land (proposed by bob-cli-hn.9--2 note #2): bob-mac-capture master exact-SHA run 42250497927 on 5b0dca6 (hn.9 verdict fix) fails exactly the cluster h7 now tracks: CaptureSeparatorToggleTests (9 alias/undo incl. slash/backslash type-menu and comma-after-complete-target-run), CapturePanelModelTests comma partial/exact route (2), CaptureEditorWordMotionTests.testMotionsLeaveTextAndUndoUntouched; the 15-minute swift test guard fired again (sampling xctest). testMoveThenPullInBackAndInboxCarryOneAnswerAndSeed passed after 5b0dca6's seed-count fix. Every Pull-In verdict, footer-contract, inbox-route and design test passed, so the red Test step is not caused by bob-cli-hn.

> **+1** by `bob-cli-hg.land` · 2026-11-06 17:47:52 EST
> **Observed since:** 2026-11-06 16:55:21 EST
>
> Triage of bob-cli-hg.11 note #2 (Gmail landing): bob-mac-capture exact-SHA macOS CI run 42256754534 for a2aab30 (Gmail preview) had Lint+Build green and all 16 new Gmail tests passing, while the Test step failed 12 pre-existing XCTests (word-motion, comma partial/exact route, separator-toggle alias/undo family) byte-identical to clean base 5b0dca6. Same 12-node cluster this task already names as remaining red; no new task created.

> **+1** by `bob-cli-hz.land` · 2026-11-06 22:54:47 EST
> **Observed since:** 2026-11-06 22:41:57 EST
>
> bob-cli-hz.land (2026-11-07): proposed by bob-cli-hz.1 note #1 and bob-cli-hz.3 note #1. The same 12-test baseline (CaptureEditorWordMotionTests.testMotionsLeaveTextAndUndoUntouched; CapturePanelModelTests.testCommaCommitsPartialRouteThenBobOpensParentTaskPicker, testCommaOnExactRouteUsesBobRewriteLane; CaptureSeparatorToggleTests backslash/slash type-menu, comma next-parent, delayed alias, native undo, period x2, semicolon, move-undo) fails on bob-mac-capture master 11dcba7 (run 42268256300), cbb50dc (42278025697), 418604a (42301790718), and current HEAD 4fbbe84 (42323414005), plus clean-base snapshot dd6afd15 (42308430792). Single-run 5s waitUntil flakes seen alongside: CaptureHashAliasDoubleTapTests.testSlowDoubleTapClosesMenuWithOneLiteralBackslash (snapshot 2e21f772 run 42310508038), testSlowSlashDoubleTapClosesMenuWithOneLiteralSlash and testUndoAfterHashAliasRestoresLiteralWithoutRetriggering (snapshot f1a0649a run 42278074963). The bob-cli-hz relation tests failing on 4fbbe84 are epic-caused and tracked on bob-cli-hz, not here.

> **+1** by `bob-cli-je.land` · 2026-11-09 19:30:58 EST
> **Observed since:** 2026-11-09 19:22:41 EST
>
> Landing triage of bob-cli-je.3 note #2: phase independently saw the 15-minute swift-test watchdog (sampling xctest, fatalError) identically on clean base 5a28892/run 42725629824 and merge-row wording head a5a0ffb/runs 42725854554 and 42725895948. The report points to CapturePanelModelTests/CaptureParentTaskPanelTests waitUntil; transfer presentation tests and 2395 portable tests pass. This corroborates the still-open watchdog investigation; no fresh CI run by this lander and no duplicate task.

## References

- file:explicit:158794c224e27f034e87d84c
- file:explicit:2ddc54ea7b2c3c3427488ee5

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-h7: bob-mac-capture macOS CI red again since Go To commits fde8211/70c0839/5960b31: backslash insert helper, chip refetch, and error-prefix XCTests fail and swift test hits the 15-minute guard [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1bf][1] | Ranking the most impactful open task beads for an impact-ranking research report | 1 |
| read-by | [agent:bob-cli-h2.land][2] | Check whether my +1 landed | 3 |
| read-by | [agent:bob-cli-h4.4--5][3] | Assess whether the repeated Mac CI failures on this integration are the same existing defect | 1 |
| read-by | [agent:bob-cli-h8.land][4] | Check status of task beads the epic was meant to close | 3 |
| read-by | [agent:bob-cli-ha.land--2][5] | Need the known 12-failure Mac baseline cluster to compare against this CI run | 1 |
| read-by | [agent:bob-cli-he.land][6] | Need the candidate report for bob-mac-capture macOS CI hang and failing XCTests | 2 |
| read-by | [agent:bob-cli-hg.land][7] | Read rest of mac CI tracker notes | 3 |
| read-by | [agent:bob-cli-hj.land][8] | Judge whether bob-cli-hj.6 macOS footer-contract follow-up duplicates this report | 1 |
| read-by | [agent:bob-cli-hl.5.1.land--4][9] | Compare fresh macOS CI failures with the approved baseline beads | 2 |
| read-by | [agent:bob-cli-hn.land][10] | Check status of tracker referenced by bob-cli-hn child follow-ups | 3 |
| read-by | [agent:bob-cli-hn.land--4][10] | Verify corroborated resolved follow-up status for epic closeout note | 1 |
| read-by | [agent:cl--1][11] | Determine whether the current macOS CI failures duplicate this open follow-up | 2 |
| read-by | [agent:research.3b.final][12] | Verify links and status after the link/update command timed out | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.1bf/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h2.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-h4.4.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ha.land.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-he.land/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hg.land/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hj.land/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hl.5.1.land.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hn.land.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.cl.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.final/README.md

<!-- sase:referenced-by:end -->
