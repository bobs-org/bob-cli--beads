# Bead: bob-cli-13o.5 — The New snippet card, Control-G T, receipts, and publishing

[Bead Pages](../README.md) / [bob-cli-13o](README.md) / bob-cli-13o.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13n.plan.md) · **Assignee:** `bob-cli-13o.5` · **Size:** medium
**Created:** 2026-12-22 15:37:33 EST · **Closed:** 2026-12-23 09:11:13 EST
**Plan:** [202612/capture\_new\_snippet\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_new_snippet_card.md)

## Description

mac-snippet-card: in bob-mac-capture, build the card and its keys, open it from Control-G T and the Edit menu, save, restore the editor exactly, publish in the background, and show the receipt.

## Notes

[2026-12-23T12:25:00Z · bob-cli-13o.5] HAND-OVER for phase 6: (1) Command-E already works inside the card (CaptureSnippetCardKeyMapper .edit -> state.edit on a collision) and the edit layout has design images; phase 6 owns its acceptance. (2) Opening with origin .picker already closes back to requestFocus(.snippetPickerFilter). (3) A dismissed or faded receipt is not kept, so a Settings row must hold the last result published by SnippetPublisher itself. (4) docs/keyboard.md sits exactly at its 6000-word cap: trim or split before adding card docs. (5) Latency from an offscreen release build with forced full-panel layout, not a formal Mac measurement: a key in Trigger or Text p50 3.4 ms, p95 4-9 ms; open to focused field p50 49 ms, p95 187 ms over 20 opens in a loop that also closes the card each time. The p95 is over the 100 ms budget, so measure the snippet-card-open signpost with Scripts/capture-perf-report on the real app. The card body is an overlay on a fixed-height clear view on purpose: without it each key laid out the whole panel (about 32 ms).

[2026-12-23T12:25:09Z · bob-cli-13o.5] PROPOSED FOLLOW-UP: bob-mac-capture docs/protocol.md is over its word budget on clean master — just docs-check fails with "over budget at 6002 words (cap 6000 for reference/)" at 8e0b92f7, before this phase; trim three words or split the page.

[2026-12-23T12:25:17Z · bob-cli-13o.5] PROPOSED FOLLOW-UP: MeetingNotesSessionTests.testLateListCannotReplaceNewerChooserGeneration fails under load — failed 3 of 3 runs of swift test --parallel on Linux, passes alone and in the serial suite that CI and portable-check run; one parallel run of the clean base with 8 workers did not show it, so it looks timing-sensitive rather than proven to predate this phase. This phase does not touch that code.

[2026-12-23T13:11:49Z · bob-cli-13o.5--1] UPDATE to note #2: no follow-up needed. Upstream trimmed docs/protocol.md in f874cef9/816e2bfd, and just docs-check passes on the combined tree.

[2026-12-23T14:11:13Z · bob-cli-13o.5--3] LANDED: bob-mac-capture 3373c733d9f30c1eb081ce301362923820740f51 on origin/master (26 files), "feat(capture): save a new snippet from the capture panel".

VERIFIED: (1) Pre-landing macOS CI run 51341294859 passed every required job on the same files. (2) Scripts/macos-ci-check --landed exited 0: the landed tree 302b1214 matches the tree that run 51341294859 tested. (3) Every capture-snippet-card-* and capture-snippet-receipt-* CI image was judged in light, dark, and contrast on run 51332028446. (4) 3,982 Linux tests ran, 2 skipped, none failed. (5) No epic symbols remain for this bead.

NOT VERIFIED OR MEASURED: (a) The landed check matched files only. It does not cover the landed commit bundle stamp, which master CI run 51351188376 checks; at close its scripts job had passed and its macos job was still queued. (b) Opening the card had p95 187 ms in an offscreen release build, over the 100 ms budget. Phase 6 must measure the snippet-card-open signpost on the real app (see note 1). (c) No test covers the SASE recipe menu closing when the card opens; that was confirmed only by reading the code.

## Dependencies

- **Depends on:** [bob-cli-13o.4](bob-cli-13o.4.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13o.6](bob-cli-13o.6.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13o.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13o.5.md) | [bob-cli-13o.5](bob-cli-13o.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@3373c73`](https://github.com/bobs-org/bob-mac-capture/commit/3373c733d9f30c1eb081ce301362923820740f51) | feat(capture): save a new snippet from the capture panel | [bob-cli-13o.5](bob-cli-13o.5.md) | 2026-12-23 09:04:30 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13o.5--2][1] | Confirm the acceptance criteria before landing the New snippet card | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13o.5.md

<!-- sase:referenced-by:end -->
