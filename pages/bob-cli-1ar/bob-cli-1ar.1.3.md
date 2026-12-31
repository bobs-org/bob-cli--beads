# Bead: bob-cli-1ar.1.3 — Ctrl-G Return submits one item and keeps the rest

[Bead Pages](../README.md) / [bob-cli-1ar.1](bob-cli-1ar.1.md) / bob-cli-1ar.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1ar--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ar.md) · **Assignee:** `bob-cli-1ar.1.3` · **Size:** medium
**Created:** 2026-12-30 01:31:32 EST · **Closed:** 2026-12-30 17:41:49 EST
**Plan:** [202612/capture\_one\_item.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_one_item.md)

## Description

one-item-submit: in bob-mac-capture, route Ctrl-G Return through bob capture-split and the existing submit path, hold the other items safely, and restore them on success, cancel, hide, stash, and quit.

## Notes

[2026-12-30T21:42:55Z · bob-cli-1ar.1.3--1] PROPOSED FOLLOW-UP: Add two hosted tests for one-item capture in bob-mac-capture — Restart waiting on an in-flight one-item write, and a saved template keeping its link while its rows remain, are implemented but untested.

[2026-12-30T21:43:09Z · bob-cli-1ar.1.3--1] For phase 4: docs/capture-panel.md and docs/keyboard.md are at the docs gate 6,000-word limit, so trim before adding text. Pre-landing macOS CI passed on the phase 3 tree: https://github.com/bobs-org/bob-mac-capture/actions/runs/52837789650 (7,975 tests, 0 failures, all 21 CaptureOneItemHostedTests ran).

[2026-12-30T22:41:49Z · bob-cli-1ar.1.3--2] Verified landed: bob-mac-capture 0da1bdfd on origin/master passed macOS CI (https://github.com/bobs-org/bob-mac-capture/actions/runs/52846122380, headSha matches): 7,992 tests, 0 failures, 2 skipped, all 21 CaptureOneItemHostedTests passed, including the merge with a219a1d1. Lint, bundle, launch smoke test and install passed. No epic symbols left.

## Dependencies

- **Depends on:** [bob-cli-1ar.1.2](bob-cli-1ar.1.2.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [bob-cli-1ar.1.4](bob-cli-1ar.1.4.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1ar.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ar.1.3.md) | [bob-cli-1ar.1.3](bob-cli-1ar.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@0da1bdf`](https://github.com/bobs-org/bob-mac-capture/commit/0da1bdfd9542bd92aaa60972ece6c981ea8eb41e) | feat(capture): send one item with Control-G Return and keep the rest | [bob-cli-1ar.1.3](bob-cli-1ar.1.3.md) | 2026-12-30 16:43:57 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1ar.1.3--1][1] | Check for changes and notes before landing the phase | 1 |
| read-by | [agent:bob-cli-1ar.1.5][2] | Check completed sibling phase notes and commits | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ar.1.3.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1ar.1.5/README.md

<!-- sase:referenced-by:end -->
