# Bead: bob-cli-xq.3 — Obsidian readers and note gestures

[Bead Pages](../README.md) / [bob-cli-xq](README.md) / bob-cli-xq.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1md](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1md.md) · **Assignee:** `bob-cli-xq.3` · **Size:** medium
**Created:** 2026-12-13 14:53:35 EST · **Closed:** 2026-12-13 16:20:24 EST
**Plan:** [202612/note\_bullet\_datetimes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/note_bullet_datetimes.md)

## Description

obsidian-stamps: port the strip rule to the plugins' split, promote, and block-ID naming code, then stamp notes opened with Ctrl+Shift+O and o/O when they are finished.

## Notes

[2026-12-13T21:20:18Z · bob-cli-xq.3] PROPOSED FOLLOW-UP: test-ledger-tools-nav-groups-tree-performance tree-index 8k-file budget failed once under load 10.1 (32.42ms vs 30ms) then passed in isolation — flake, unrelated to note-stamp work

[2026-12-13T21:20:24Z · bob-cli-xq.3] Obsidian readers and note gestures shipped in bob-plugins: byte-identical note-stamp twins (cycler 021, nav/block-id 014) plus NS1–NS17 vectors; split/promote/block-ID naming/display strip the canonical lead; Ctrl+Shift+O and o/O stamp finished notes (unsigned *YYYY-MM-DD HH:MM* — ) including sibling Enter rows, ^prj ## Notes, CRLF, and bob.noteStamp undo origin; creation/nested/Gmail/canonical/empty-req/drawer cases stay plain. Verified: npm run build:check, 11924 unit tests pass, docs:check and docs:inventory:check pass, test:e2e:task-settle-undo pass, bob plugins sync deployed cycler 1.67.0 / nav 2.116.0 / block-id 1.47.0. One perf flake (tree index 32.42ms/30ms under load 10.1) passed on retry; recorded as PROPOSED FOLLOW-UP. epic-symbols empty. Did not close parent bob-cli-xq.

## Dependencies

- **Depends on:** [bob-cli-xq.1](bob-cli-xq.1.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xq.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xq.3/README.md) | [bob-cli-xq.3](bob-cli-xq.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@323972a`](https://github.com/bobs-org/bob-plugins/commit/323972abd912f78f5a3a992256f8f0a29a8c4565) | feat(task-notes): stamp notes added to existing tasks | [bob-cli-xq.3](bob-cli-xq.3.md) | 2026-12-13 16:21:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xq.3][1] | Confirm close status after finalizer keep on linked repo | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xq.3/README.md

<!-- sase:referenced-by:end -->
