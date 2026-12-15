# Bead: bob-cli-4i.5 — Highlight \`!\` tokens and preview completions in Bob Mac Capture

[Bead Pages](../README.md) / [bob-cli-4i](README.md) / bob-cli-4i.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.5a` · **Assignee:** `bob-cli-4i.5` · **Size:** medium
**Created:** 2026-10-05 15:13:24 EDT · **Closed:** 2026-10-05 16:48:19 EDT
**Plan:** [202610/bang\_task\_complete.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/bang_task_complete.md)

## Description

mac_preview: in bob-mac-capture, map the `task_complete_*` spans to the shared complete-green and the route/block-ID colors, decode the `task_complete` result, add a pure CaptureTaskCompletePresentation and the completion preview card (struck task, transition, subtasks, ledger, unblocked), and update footer, notification, and VoiceOver copy. Add real-bob fixtures, tests, and README. Commit, then get macOS CI green.

## Notes

[2026-10-05T20:48:19Z · bob-cli-4i.5--2] macOS CI green on bob-mac-capture run 37370371341 (commit 547dbc8, macOS 26 SwiftPM 4m33s); epic-symbols clean

## Dependencies

- **Depends on:** [bob-cli-4i.4](bob-cli-4i.4.md) ✓ · ⧖ 2026-10-05
- **Blocks:** [bob-cli-4i.6](bob-cli-4i.6.md) ✓ · ⧖ 2026-10-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-4i.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-4i.5/README.md) | [bob-cli-4i.5](bob-cli-4i.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@c7003c3`](https://github.com/bobs-org/bob-mac-capture/commit/c7003c3eda425a771c3c9c1ca36c08904a7d073b) | feat(capture): preview task completions | [bob-cli-4i.5](bob-cli-4i.5.md) | 2026-10-05 16:19:15 EDT |
| bob-mac-capture | [`bob-mac-capture@547dbc8`](https://github.com/bobs-org/bob-mac-capture/commit/547dbc8622475ccd57329618a6b50df772091089) | fix(capture): restore ViewBuilder on toggle preview | [bob-cli-4i.5](bob-cli-4i.5.md) | 2026-10-05 16:32:21 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-4i.5][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-4i.5--1][2] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-4i.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-4i.5.md

<!-- sase:referenced-by:end -->
