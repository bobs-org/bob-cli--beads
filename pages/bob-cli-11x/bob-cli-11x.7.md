# Bead: bob-cli-11x.7 — Mac In this capture picker, single-undo splice, spans, previews

[Bead Pages](../README.md) / [bob-cli-11x](README.md) / bob-cli-11x.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7f.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.7f.plan.md) · **Assignee:** `bob-cli-11x.7` · **Size:** medium
**Created:** 2026-12-21 08:39:35 EST · **Closed:** 2026-12-22 01:35:46 EST
**Plan:** [202612/same\_capture\_dependencies.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/same_capture_dependencies.md)

## Description

mac-picker: in bob-mac-capture, add a grammar-53 gate for --draft-candidates and an In this capture section with above/below badges and a ^ filter. Apply draft_edits as one native undo, add draft_ref capsule spans and endpoint underlines, and show a this capture preview pill. The macOS CI run on the exact SHA must be green.

## Notes

[2026-12-22T00:36:11Z · bob-cli-11x.7] PROPOSED FOLLOW-UP: capture-complete -D disables every "below" draft row with "the draft edit did not preserve the task identities" — src/native/capture_complete/draft_candidates.rs compares parsed_target.start == target.start, but inserting the reference on an earlier line shifts every later item, so a later target never matches, named or unnamed. Reproduced at 3f8c0935 with "@bob\n- Prep the release &\n- Ship it ^ship". Mac Capture already shows and applies below rows, so until this is fixed they only show that reason. Compare against the start shifted by the owner edit, and add a below-target test.

[2026-12-22T00:36:20Z · bob-cli-11x.7] PROPOSED FOLLOW-UP: dry-run dependency_updates with role blocked_task do not say whether the dependent is in the draft — mark_draft_identities_in_summaries (src/native/capture/plan.rs) marks the prerequisite, which for * is the item itself, so a vault dependent such as *sase:deep-link also carries in_draft: true. Mac Capture works around it by matching the dependent to another capture in the same batch. Skip the current item and report the dependent, e.g. dependent_in_draft.

[2026-12-22T00:36:29Z · bob-cli-11x.7] PROPOSED FOLLOW-UP: capture-parse resolved_span for &- onto an unnamed task covers the whole item line, not the title text the docs promise — editor_parse.rs sets title_span to (item.start, item.end). Mac Capture therefore underlines only spans that match a reported block ID and underlines nothing for an unnamed &- target.

[2026-12-22T00:36:37Z · bob-cli-11x.7] PROPOSED FOLLOW-UP: bob-mac-capture master CI has been red in Test since grammar 53 landed there (runs 50904114602 to 50917490722, HEAD 7d2ea54a), so Bundle, launch and install gates are skipped — 7 SASE tests: SasePreloadTests.testEditsRefuseClosedGate (replaces "grammar":52 in a fixture that is now 53) and CaptureEditorHighlightTests.testRecipeTintAndIncompleteHintsRequireGrammar52 (expects grammar == 52), plus SaseLspStoreTests.testMissingBobCompletionDoesNotDismissSaseAndDoesNotCallCaptureComplete and four SaseDirectiveExpansionTests (testBobExpansionBackspaceAndUndoRestoreTheLiteralTrigger, testDirectiveMenuUsesBobFieldsAfterTaskTag, testDelayedBobReplaysImmediateRecipeTextAfterTheExpansion, testDelayedBobAndQueuedReturnDoNotSubmitAnEmptyRecipe). None touch draft dependencies.

[2026-12-22T00:36:44Z · bob-cli-11x.7] PROPOSED FOLLOW-UP: docs gate budgets are red on pages this phase did not grow — reference/mac-capture/capture-panel.md (6022 of 6000 words) and plugins/bob-ledger-tools.md (6029), beside the already recorded bob-navigation-hotkeys.md and plugin-apis.md.

[2026-12-22T01:50:35Z · bob-cli-11x.7--2] Commit 9700d631 resolved the 7 SASE tests of note 4: its master run 50937878641 is green, and all 7 passed in this phase's gate run 50940487528.

[2026-12-22T01:50:41Z · bob-cli-11x.7--2] PROPOSED FOLLOW-UP: on macOS Mac Capture sends Bob different bytes than the draft holds. Foundation's Process decomposes its arguments, so é (c3 a9) reaches Bob as e plus U+0301 (65 cc 81); reproduced on the mac with a small Swift program, and it is why a hosted test with é failed in gate run 50940487528. Two effects, both older than this phase: every Bob byte offset after an accented letter is one too high per letter, so pickers, spans and rewrites miss their place, and captured text is likely stored decomposed. This phase only withholds --draft-candidates for such drafts (BobProcessClient.argumentKeepsItsBytes), so they keep the vault rows. The real fix is to launch Bob without Process (posix_spawn) or pass the draft another way; then drop that gate and its sentence in docs/relationship-pickers.md.

[2026-12-22T01:50:46Z · bob-cli-11x.7--2] PROPOSED FOLLOW-UP: in the Mac Capture editor an underline painted with a bare .single is never cleared. It lands in SwiftUI's underline key, while clearEditorHighlightAttributes only resets AppKit's key; confirmed on the mac with a small Swift program. This phase's endpoint underline names NSUnderlineStyle.single and is fixed, but two older call sites in CapturePanelModel.paintHighlighting still use the bare form: link spans (category.isUnderlined) and template diagnostics. Text that stops being a link may stay underlined. Clear both keys, or name the AppKit type there, and switch their tests to match.

[2026-12-22T03:06:47Z · bob-cli-11x.7--3] PROPOSED FOLLOW-UP: Mac SaseLspStoreTests.testFenceReindentsAMultilineInsertWithTheStructuralPrefix looks flaky on macOS CI. It was the only failure in bob-mac-capture master run 50949703964 attempt 1 (afc004b1): SaseLspStoreTests.swift:44 timedOut("sase menu") after 6.3 s. It passed in 0.3 s in this phase's gate run 50948720223 (base 9700d631), and afc004b1 only changes Pull-In links. Attempt 2 of the master run was already queued by someone else; its result says whether this is a flake or a regression from afc004b1.

[2026-12-22T04:04:07Z · bob-cli-11x.7--4] Settles note #9: SaseLspStoreTests.testFenceReindentsAMultilineInsertWithTheStructuralPrefix is a flake, not a regression. Master run 50949703964 attempt 2 passed on the unchanged SHA afc004b1, and master run 50960960780 (39541229) is green. It timed out the same way (6.2 s) in this phase's gate run 50960201767.

[2026-12-22T06:35:46Z · bob-cli-11x.7--7] Landed as bob-mac-capture 5fbaf5fe on master. Its own push run 50985652713 (exact SHA, attempt 1) is green: 6917 tests, 2 skipped, 0 failures, with all 19 CaptureDraftDependencyTests, all 9 CaptureDraftDependencyHostedTests and BobProcessClientTests.testDraftThatCannotReachBobByteForByteKeepsVaultRows passing. Bundle, plist and signature, launch smoke test, and install and reinstall passed too. Still open for the epic: note 1 (below rows stay disabled until bob-cli is fixed) and note 7 (drafts with accented letters get no In this capture rows).

## Dependencies

- **Depends on:** [bob-cli-11x.5](bob-cli-11x.5.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [bob-cli-11x.6](bob-cli-11x.6.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11x.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11x.7.md) | [bob-cli-11x.7](bob-cli-11x.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@5fbaf5f`](https://github.com/bobs-org/bob-mac-capture/commit/5fbaf5fe37e39fdbc462655ebf8260d7f4c6d17a) | feat(capture): add In this capture picker rows for draft dependencies | [bob-cli-11x.7](bob-cli-11x.7.md) | 2026-12-22 00:57:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11x.7--6][1] | Writing the commit message and landing watch: need the recorded notes | 2 |
| read-by | [agent:bob-cli-11y.land][2] | Check whether the Mac draft picker phase already handles the Closed scope | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11x.7.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11y.land/README.md

<!-- sase:referenced-by:end -->
