# Bead: bob-cli-13o.4 — Capture-side snipstop client, card state, and verified refresh

[Bead Pages](../README.md) / [bob-cli-13o](README.md) / bob-cli-13o.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13n.plan.md) · **Assignee:** `bob-cli-13o.4` · **Size:** medium
**Created:** 2026-12-22 15:37:33 EST
**Plan:** [202612/capture\_new\_snippet\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_new_snippet_card.md)

## Description

mac-authoring-core: in bob-mac-capture, add the snipstop write client, reply models, card state machine, scope and status rules, fixtures from the real binary, and a catalog refresh that proves a save is live. No visible UI.

## Notes

[2026-12-22T22:22:31Z · bob-cli-13o.4] For mac-snippet-card and mac-edit-and-picker, everything is in CaptureCore plus three members of SnipstopCatalogStore. (1) CaptureSnippetCardState is the whole card as a value: forward input to it, run conversionRequest (escape) once, checkRequest after typing settles, and the save in Effect.save, and hand each reply back. Effect.saved carries the SnipstopLiveExpectation for the store's refreshUntilLive; false means 'saved, but this list has not refreshed'. (2) Get the client from store.makeAuthoringClient() and the catalogs from store.cardCatalog, and call updateCatalog when either snapshot changes. Call requestSaseScope() on open. (3) Edit mode is already in the state: pressEdit, pressEscape, the digest, and a snippet changed elsewhere. (4) destination comes from CaptureSnippetCardDestination(dryRun:unpublished:), where unpublished is this session's saved but unpublished triggers. (5) Sentences beyond the plan's table: 'Checking snipstop…' before the first export, 'Checking the text…' when Text was edited before a selection was converted, '#[bd] works only in SASE recipes · ⌃S' for a Global snippet that calls a recipe one, and 'q was changed outside this card' while editing. (6) Esc is consumed while a save runs, because a started save cannot be taken back. (7) A trigger that the warm catalogs cannot place in one scope (more than one line, or a variable) shows as taken until the check answers. (8) Receipts are not modelled here; SnipstopPublishReport has every field they need. Fixtures: Tests/Fixtures/snippet-authoring, from snipstop d9871b0.

[2026-12-23T00:07:27Z · bob-cli-13o.4--1] PROPOSED FOLLOW-UP: bob-mac-capture Scripts/macos-ci-check gives up while still queued — on 2026-12-22 its 5400 second total deadline ended with every macOS job still queued (about 25 jobs waiting on the repo, one running). A timeout cancels the run, so the retry starts again at the back of the queue. Consider not counting queued time against the total deadline, or a much longer default. BOB_MACOS_CI_TOTAL_SECONDS=36000 is the workaround used here.

[2026-12-23T05:36:05Z · bob-cli-13o.4--2] PROPOSED FOLLOW-UP: flaky test in bob-mac-capture, CaptureCoreTests.CaptureCopyTextSequenceTests — testCopiesInReverseOrderWithTheHistoryInterval and testNewCopySequenceCancelsTheOlderSequence wait for a main-actor Task with a fixed number of Task.yield() calls, so the last write is sometimes missing. Reproduced on Linux at master 7ea8cb49 plus this phase's changes, which do not touch the test or CaptureCopyTextSequence.swift: the class alone failed 4 of 40 runs, 8 at a time (line 101 three times, line 31 once). It passes on rerun. Fix: await the sequence's own task instead of counting yields. bob-cli-12c.1.2 saw the same test fail. Separately, note 2 needs no work: master ce274e64 and 800664b4 stopped counting queued time against one total deadline and put all Mac checks in one job.

## Dependencies

- **Depends on:** [bob-cli-13o.2](bob-cli-13o.2.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13o.5](bob-cli-13o.5.md) ◐ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13o.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13o.4.md) | [bob-cli-13o.4](bob-cli-13o.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@16adfdc`](https://github.com/bobs-org/bob-mac-capture/commit/16adfdce994c1dde6098d93aa49d33ed4587eff3) | feat(snippets): add the client and card state for saving snippets | [bob-cli-13o.4](bob-cli-13o.4.md) | 2026-12-23 03:59:41 EST |
