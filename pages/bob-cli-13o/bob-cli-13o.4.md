# Bead: bob-cli-13o.4 — Capture-side snipstop client, card state, and verified refresh

[Bead Pages](../README.md) / [bob-cli-13o](README.md) / bob-cli-13o.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13n.plan.md) · **Assignee:** `bob-cli-13o.4` · **Size:** medium
**Created:** 2026-12-22 15:37:33 EST · **Closed:** 2026-12-23 05:53:38 EST
**Plan:** [202612/capture\_new\_snippet\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_new_snippet_card.md)

## Description

mac-authoring-core: in bob-mac-capture, add the snipstop write client, reply models, card state machine, scope and status rules, fixtures from the real binary, and a catalog refresh that proves a save is live. No visible UI.

## Notes

[2026-12-22T22:22:31Z · bob-cli-13o.4] For mac-snippet-card and mac-edit-and-picker, everything is in CaptureCore plus three members of SnipstopCatalogStore. (1) CaptureSnippetCardState is the whole card as a value: forward input to it, run conversionRequest (escape) once, checkRequest after typing settles, and the save in Effect.save, and hand each reply back. Effect.saved carries the SnipstopLiveExpectation for the store's refreshUntilLive; false means 'saved, but this list has not refreshed'. (2) Get the client from store.makeAuthoringClient() and the catalogs from store.cardCatalog, and call updateCatalog when either snapshot changes. Call requestSaseScope() on open. (3) Edit mode is already in the state: pressEdit, pressEscape, the digest, and a snippet changed elsewhere. (4) destination comes from CaptureSnippetCardDestination(dryRun:unpublished:), where unpublished is this session's saved but unpublished triggers. (5) Sentences beyond the plan's table: 'Checking snipstop…' before the first export, 'Checking the text…' when Text was edited before a selection was converted, '#[bd] works only in SASE recipes · ⌃S' for a Global snippet that calls a recipe one, and 'q was changed outside this card' while editing. (6) Esc is consumed while a save runs, because a started save cannot be taken back. (7) A trigger that the warm catalogs cannot place in one scope (more than one line, or a variable) shows as taken until the check answers. (8) Receipts are not modelled here; SnipstopPublishReport has every field they need. Fixtures: Tests/Fixtures/snippet-authoring, from snipstop d9871b0.

[2026-12-23T00:07:27Z · bob-cli-13o.4--1] PROPOSED FOLLOW-UP: bob-mac-capture Scripts/macos-ci-check gives up while still queued — on 2026-12-22 its 5400 second total deadline ended with every macOS job still queued (about 25 jobs waiting on the repo, one running). A timeout cancels the run, so the retry starts again at the back of the queue. Consider not counting queued time against the total deadline, or a much longer default. BOB_MACOS_CI_TOTAL_SECONDS=36000 is the workaround used here.

[2026-12-23T05:36:05Z · bob-cli-13o.4--2] PROPOSED FOLLOW-UP: flaky test in bob-mac-capture, CaptureCoreTests.CaptureCopyTextSequenceTests — testCopiesInReverseOrderWithTheHistoryInterval and testNewCopySequenceCancelsTheOlderSequence wait for a main-actor Task with a fixed number of Task.yield() calls, so the last write is sometimes missing. Reproduced on Linux at master 7ea8cb49 plus this phase's changes, which do not touch the test or CaptureCopyTextSequence.swift: the class alone failed 4 of 40 runs, 8 at a time (line 101 three times, line 31 once). It passes on rerun. Fix: await the sequence's own task instead of counting yields. bob-cli-12c.1.2 saw the same test fail. Separately, note 2 needs no work: master ce274e64 and 800664b4 stopped counting queued time against one total deadline and put all Mac checks in one job.

[2026-12-23T10:53:38Z · bob-cli-13o.4--4] Landed on bob-mac-capture master as 16adfdce, on base bd57442b. What was verified:
(1) Pre-landing macOS gate, run 51257909832 on base 7ea8cb49: green, with both test
shards, bundle, launch and install. This was the first run of the hosted
SnipstopCatalogStoreTests. (2) After the fast-forward to bd57442b: all 3905 Linux tests
ran with 0 failures and 2 skips; lint on the changed Swift files, check-scripts, and the
Mac bundle and type-check of every test target passed. (3) Landed check: 16adfdce's own
master run 51292530004 never got a macOS result. No runner picked up its macos job in two
attempts, and the gate stopped retrying because master had moved. The landed check that
passed is Scripts/macos-ci-check --landed 9bd9fdb9 (run 51303404940, every required step
green). 9bd9fdb9 is the direct child of 16adfdce and changes only Scripts/macos-ci-check,
its test, and docs/develop/ci.md, so the Swift sources and tests are identical. (4) One
end-to-end run of the client against the real snipstop binary in a throwaway home.
An earlier Linux run hit the known flake CaptureCopyTextSequenceTests (4 of 40 runs fail
alone); see note 3 for the proposed follow-up.

## Dependencies

- **Depends on:** [bob-cli-13o.2](bob-cli-13o.2.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13o.5](bob-cli-13o.5.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13o.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13o.4.md) | [bob-cli-13o.4](bob-cli-13o.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@16adfdc`](https://github.com/bobs-org/bob-mac-capture/commit/16adfdce994c1dde6098d93aa49d33ed4587eff3) | feat(snippets): add the client and card state for saving snippets | [bob-cli-13o.4](bob-cli-13o.4.md) | 2026-12-23 03:59:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13b.land][1] | Attribute precommit counts, stops and landed waits for the approved bob-cli-13b comparison | 1 |
| read-by | [agent:bob-cli-13m.1.land][2] | See prior mentions of the flaky copy-sequence test | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13b.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.land/README.md

<!-- sase:referenced-by:end -->
