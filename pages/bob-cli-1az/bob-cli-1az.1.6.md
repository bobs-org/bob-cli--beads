# Bead: bob-cli-1az.1.6 — Decline a record in Bob Mac Capture

[Bead Pages](../README.md) / [bob-cli-1az.1](bob-cli-1az.1.md) / bob-cli-1az.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1az--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-1az.md) · **Assignee:** `bob-cli-1az.1.6` · **Size:** medium
**Created:** 2026-12-30 14:44:48 EST · **Closed:** 2026-12-31 08:10:28 EST
**Plan:** [202612/fast\_question\_close.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/fast_question_close.md)

## Description

mac: add the no-record button and key to the question previews by applying bob's draft edit.

## Notes

[2026-12-31T13:05:44Z · bob-cli-1az.1.6--1] PROPOSED FOLLOW-UP: Style inline Markdown in the Mac question banners — CaptureQuestionCloseBanner and CaptureQuestionDeclinedBanner draw the answer with Text(verbatim:), so an answer such as Run `bob pair`. shows its backticks, while the filed record card styles the same answer as code. Cosmetic; seen in the CI render capture-no-record-question-declined-unread.

[2026-12-31T13:10:28Z · bob-cli-1az.1.6--2] Landed in bob-mac-capture as b45f6fd0 on origin/master. macos-ci-check --landed exited 0 by file match: the landed tree c2e0de57 is identical to the tree that passed CI run 52962674038 (7,027 tests, 0 failures, 2 skipped; No record panel tests and renders reviewed). Master CI run 52969992141 was still in progress at close; it alone covers the landed bundle stamp.

## Dependencies

- **Depends on:** [bob-cli-1az.1.3](bob-cli-1az.1.3.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [bob-cli-1az.1.7](bob-cli-1az.1.7.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-1az.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-1az.1.6.md) | [bob-cli-1az.1.6](bob-cli-1az.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@b45f6fd`](https://github.com/bobs-org/bob-mac-capture/commit/b45f6fd097b2abd399277026273f054481d4b340) | feat(capture): close a question without a record from the preview | [bob-cli-1az.1.6](bob-cli-1az.1.6.md) | 2026-12-31 08:06:22 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1az.1.6--1][1] | Need the phase scope before landing | 1 |
| read-by | [agent:bob-cli-1az.1.7][2] | Check prior phase 6 notes and outputs | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-1az.1.6.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.7/README.md

<!-- sase:referenced-by:end -->
