# Bead: bob-cli-11x.7 — Mac In this capture picker, single-undo splice, spans, previews

[Bead Pages](../README.md) / [bob-cli-11x](README.md) / bob-cli-11x.7

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7f.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.7f.plan.md) · **Assignee:** `bob-cli-11x.7` · **Size:** medium
**Created:** 2026-12-21 08:39:35 EST
**Plan:** [202612/same\_capture\_dependencies.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/same_capture_dependencies.md)

## Description

mac-picker: in bob-mac-capture, add a grammar-53 gate for --draft-candidates and an In this capture section with above/below badges and a ^ filter. Apply draft_edits as one native undo, add draft_ref capsule spans and endpoint underlines, and show a this capture preview pill. The macOS CI run on the exact SHA must be green.

## Notes

[2026-12-22T00:36:11Z · bob-cli-11x.7] PROPOSED FOLLOW-UP: capture-complete -D disables every "below" draft row with "the draft edit did not preserve the task identities" — src/native/capture_complete/draft_candidates.rs compares parsed_target.start == target.start, but inserting the reference on an earlier line shifts every later item, so a later target never matches, named or unnamed. Reproduced at 3f8c0935 with "@bob\n- Prep the release &\n- Ship it ^ship". Mac Capture already shows and applies below rows, so until this is fixed they only show that reason. Compare against the start shifted by the owner edit, and add a below-target test.

[2026-12-22T00:36:20Z · bob-cli-11x.7] PROPOSED FOLLOW-UP: dry-run dependency_updates with role blocked_task do not say whether the dependent is in the draft — mark_draft_identities_in_summaries (src/native/capture/plan.rs) marks the prerequisite, which for * is the item itself, so a vault dependent such as *sase:deep-link also carries in_draft: true. Mac Capture works around it by matching the dependent to another capture in the same batch. Skip the current item and report the dependent, e.g. dependent_in_draft.

[2026-12-22T00:36:29Z · bob-cli-11x.7] PROPOSED FOLLOW-UP: capture-parse resolved_span for &- onto an unnamed task covers the whole item line, not the title text the docs promise — editor_parse.rs sets title_span to (item.start, item.end). Mac Capture therefore underlines only spans that match a reported block ID and underlines nothing for an unnamed &- target.

[2026-12-22T00:36:37Z · bob-cli-11x.7] PROPOSED FOLLOW-UP: bob-mac-capture master CI has been red in Test since grammar 53 landed there (runs 50904114602 to 50917490722, HEAD 7d2ea54a), so Bundle, launch and install gates are skipped — 7 SASE tests: SasePreloadTests.testEditsRefuseClosedGate (replaces "grammar":52 in a fixture that is now 53) and CaptureEditorHighlightTests.testRecipeTintAndIncompleteHintsRequireGrammar52 (expects grammar == 52), plus SaseLspStoreTests.testMissingBobCompletionDoesNotDismissSaseAndDoesNotCallCaptureComplete and four SaseDirectiveExpansionTests (testBobExpansionBackspaceAndUndoRestoreTheLiteralTrigger, testDirectiveMenuUsesBobFieldsAfterTaskTag, testDelayedBobReplaysImmediateRecipeTextAfterTheExpansion, testDelayedBobAndQueuedReturnDoNotSubmitAnEmptyRecipe). None touch draft dependencies.

[2026-12-22T00:36:44Z · bob-cli-11x.7] PROPOSED FOLLOW-UP: docs gate budgets are red on pages this phase did not grow — reference/mac-capture/capture-panel.md (6022 of 6000 words) and plugins/bob-ledger-tools.md (6029), beside the already recorded bob-navigation-hotkeys.md and plugin-apis.md.

## Dependencies

- **Depends on:** [bob-cli-11x.5](bob-cli-11x.5.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [bob-cli-11x.6](bob-cli-11x.6.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11x.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11x.7.md) | [bob-cli-11x.7](bob-cli-11x.7.md) | 0 |
