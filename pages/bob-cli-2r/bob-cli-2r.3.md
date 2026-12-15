# Bead: bob-cli-2r.3 — Decode and present Pomodoro blocks in CaptureCore

[Bead Pages](../README.md) / [bob-cli-2r](README.md) / bob-cli-2r.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.3c` · **Assignee:** `bob-cli-2r.3` · **Size:** medium
**Created:** 2026-09-30 07:52:28 EDT · **Closed:** 2026-09-30 09:09:35 EDT
**Plan:** [202609/pomodoro\_full\_block\_preview.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202609/pomodoro_full_block_preview.md)

## Description

mac_block_model: add tolerant `pomodoro_blocks` decoding, a pure block presentation, a display-only line tokenizer, and the covers-preview-lines rule. Add real-bob fixtures for adjust, shift, start, named start, close, and a chain, plus CaptureCore tests. Commit and get macOS CI green.

## Notes

[2026-09-30T13:09:35Z · bob-cli-2r.3--1] macOS CI green: bob-mac-capture run 36719062286 (macOS 26 SwiftPM, 3m38s) for commit 642313f; no epic-symbol leftovers

## Dependencies

- **Depends on:** [bob-cli-2r.1](bob-cli-2r.1.md) ✓ · ⧖ 2026-09-30
- **Blocks:** [bob-cli-2r.4](bob-cli-2r.4.md) ✓ · ⧖ 2026-09-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-2r.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-2r.3/README.md) | [bob-cli-2r.3](bob-cli-2r.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@642313f`](https://github.com/bobs-org/bob-mac-capture/commit/642313f5e3cade199aff0da50106ba34eea8b36d) | feat(capture): decode and present Pomodoro blocks | [bob-cli-2r.3](bob-cli-2r.3.md) | 2026-09-30 09:04:35 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-2r.3][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-2r.4][2] | Need prior phase fixture generation method | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-2r.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-2r.4/README.md

<!-- sase:referenced-by:end -->
