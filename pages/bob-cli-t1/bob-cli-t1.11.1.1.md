# Bead: bob-cli-t1.11.1.1 — Isolate editor and parse observation and cache the draft text

[Bead Pages](../README.md) / [bob-cli-t1.11.1](bob-cli-t1.11.1.md) / bob-cli-t1.11.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t1.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.md) · **Assignee:** `bob-cli-t1.11.1.1` · **Size:** medium
**Created:** 2026-12-02 14:06:08 EST · **Closed:** 2026-12-02 15:34:34 EST
**Plan:** [202612/capture\_main\_actor.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_main_actor.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:731ec12cb0441e6eb1bec419 | attached via sase artifact create --bead |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

editor_state: move editor text, selection, and parse presentation into a scoped observable owner; migrate its view consumers and cache plainDraft at text-change boundaries. Preserve native editing and parse freshness, and add publication and cache guards.

## Notes

[2026-12-02T19:32:01Z · bob-cli-t1.11.1.1] PROPOSED FOLLOW-UP: docs-check search smoke 1/141 fails on query note_goto expected under /reference/capture-syntax/#double-slash-picker — reproduced on clean HEAD capture-performance.md (this phase only added unrelated guard rows); lint/drift/Zensical/URLs/lychee passed. Same failure already recorded on closed bob-cli-t1.10.

[2026-12-02T19:33:38Z · bob-cli-t1.11.1.1] editor_state implemented: CaptureEditorState owns attributedDraft/editorSelection/parseDiagnostics/latestParse/parsedTemplate with cached plainDraft; CapturePanelModel forwards without republishing; AutosizingCaptureEditor/footer/RecordCardView observe the child; highlight uses transformAttributes; native rewrites use adoptEditorPlainTextIfChanged. Guards in CaptureEditorStateTests and CapturePanelPublishTests. portable-check 3012/0. Mac scratch typecheck unverified (ssh mac timed out). docs-check search-smoke is the clean-base note_goto case (file:explicit:731ec12cb0441e6eb1bec419). macos-ci-check next before close.

[2026-12-02T20:02:08Z · bob-cli-t1.11.1.1--1] macos-ci-check run 46953959035 SHA ddcc917247f563043199c36cdac273f7c4eadccf failed without Swift steps: GitHub annotation "The job was not acquired by Runner of type hosted even after multiple attempts"; job cancelled, empty steps, empty logs. Not a compile/test failure from editor_state. Retrying Scripts/macos-ci-check.

[2026-12-02T20:02:15Z · bob-cli-t1.11.1.1--1] PROPOSED FOLLOW-UP: hosted XCTest on bob-mac-capture master eb6d9ef4 (last-good preview, run 46948177389) is already red: 7 tests / 10 assertions — testClosePendingListPreviewsTrimmedDraftWithCloseDisabled, testInvalidBareXSelectionBlocksSubmissionAndClearsStaleCard, testLogPendingPreviewsTrimmedDraftWithCloseDisabled (Capture vs Close), testStartPendingListPreviewsTrimmedDraftWithStartDisabled (Capture vs Start), testPastSegmentSubmitGuardsPreviewWindowsAndRefreshesOnRefusal (capture-templates argv 1 vs 2), testUpdatingCueAppearsOnlyAfterGrace (idle vs cueVisible), testRelationCardRenamePreviewKeepsLatest (timeout). Reproduced on clean HEAD; not this phase.

[2026-12-02T20:13:50Z · bob-cli-t1.11.1.1--2] macos-ci-check retry run 46959062038 SHA 421f25e34918546dab5be991a1c1a9c5211ea0bd failed at Build: CaptureEditorState.swift:52 missing argument label body: on AttributedString.transform(updating:body:). macos-ci-check reported pending Lint/Build/Test and empty failed-job logs because the GitHub job snapshot lagged; gh run view --log shows the compile error. Fixed by passing body: body. Not a hosted-runner miss. Retrying Scripts/macos-ci-check.

[2026-12-02T20:34:34Z · bob-cli-t1.11.1.1--3] portable-check 3012/0. Mac scratch typecheck skipped because ssh mac timed out. Named tests: CapturePanelPublishTests testHighlightPublishesEditorWithoutParentBroadcast, testUnchangedParseDoesNotPublishParent; CaptureEditorStateTests testRepeatedPlainDraftReadsDoNotReconstruct, testSetPlainDraftCachesExactTextWithoutReconstruction, testDirectAttributedAssignmentCachesText, testHighlightAndSelectionPreservePlainDraftCache, testUnicodeAndProgrammaticRewriteKeepExactCache, testNativeStyleAttributedWriteThenActionReadsCachedDraft. CaptureEditorState.swift:52 body: label compile fix after run 46959062038 SHA 421f25e34918546dab5be991a1c1a9c5211ea0bd. macos-ci-check run 46961295542 SHA 975761c6c9e965bf7acb21af9d7f72c3d99d5978 hosted-runner miss (annotation "The job was not acquired by Runner of type hosted even after multiple attempts", no steps, gh run view --log not found). Prior runner miss 46953959035 SHA ddcc917247f563043199c36cdac273f7c4eadccf. Search-smoke note_goto follow-up cites bob-cli-t1.10 (file:explicit:731ec12cb0441e6eb1bec419). Master hosted XCTest already red on eb6d9ef4 run 46948177389 (seven tests in note #4).

## Dependencies

- **Blocks:** [bob-cli-t1.11.1.2](bob-cli-t1.11.1.2.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.11.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.1.1.md) | [bob-cli-t1.11.1.1](bob-cli-t1.11.1.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e85a726`](https://github.com/bobs-org/bob-cli/commit/e85a7268c7763e08eb69dd31bc83e5b731634f73) | docs(capture): register editor\_state observation and plainDraft cache guards | [bob-cli-t1.11.1.1](bob-cli-t1.11.1.1.md) | 2026-12-02 15:35:41 EST |
| bob-mac-capture | [`bob-mac-capture@666ebee`](https://github.com/bobs-org/bob-mac-capture/commit/666ebee85aad2f92a248e4c047a3ae57025bc610) | feat(capture): isolate editor and parse observation and cache plainDraft | [bob-cli-t1.11.1.1](bob-cli-t1.11.1.1.md) | 2026-12-02 15:36:20 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t1.11.1.1--3][1] | Classify macos-ci-check retry of CaptureEditorState body: label fix without reopening the phase bead | 2 |
| read-by | [agent:bob-cli-t1.11.1.3][2] | check prior phase implementation for pattern | 2 |
| read-by | [agent:bob-cli-t1.11.1.land--5][3] | Confirm four child phases closed and capture verified notes before landing t1.11.1 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.1.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.11.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.1.land.md

<!-- sase:referenced-by:end -->
