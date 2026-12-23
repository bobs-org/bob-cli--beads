# Bead: bob-cli-13q.1.11 — Queue reading tasks created on servers

[Bead Pages](../README.md) / [bob-cli-13q.1](bob-cli-13q.1.md) / bob-cli-13q.1.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13q--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.md) · **Assignee:** `bob-cli-13q.1.11` · **Size:** medium
**Created:** 2026-12-22 18:33:41 EST · **Closed:** 2026-12-23 09:13:23 EST
**Plan:** [202612/conflict\_recovery.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/conflict_recovery.md)

## Description

refs: In bob-cli, route the reading task that `bob ref create` and server intake add to an area or project note through the note queue, keeping the reference itself filed at birth.

## Notes

[2026-12-23T14:11:21Z · bob-cli-13q.1.11] For prove (1.12): reference intake now queues its reading task as insert_reading v1 (src/native/note_queue/reading.rs, src/native/highlights_ref/reading_queue.rs), so the enrolled Mac needs a Bob that announces insert_reading before servers queue it; until then they write directly. Fleet drills are in tests/cli/reading_queue.rs. Dismissing a held reading task also sets the reference's status to abandoned (or read), and conflicts undo restores it. Docs: vault-git-sync.md Note queue and highlights-ref-sync.md Queued reading tasks. No memory notes were edited here.

[2026-12-23T14:11:29Z · bob-cli-13q.1.11] Also fixed here because a dropped reading task needs it: scan -w on a reference without a reading task recorded a new status in the note but never wrote it to the PDF marker, so the next scan took the PDF's old status for a newer change and set it back (src/native/highlights_ref/sync.rs).

[2026-12-23T14:13:23Z · bob-cli-13q.1.11] Server intake (ref create, ref jobs, gkeep pull, ref meet, scan -i) files the PDF and reference at once and queues the reading task as insert_reading in the same commit; the enrolled Mac adds it in its sync. Verified: 10 three-clone fleet tests in tests/cli/reading_queue.rs (create, duplicate create, scan before apply, book project direct, two servers reserving one ID, interrupted filing, renamed and finished parent, drop and undo, read again, waiting intake) and 11 unit tests in reading_tests.rs; full suite run once with all library, CLI, other-binary tests and doctests passing except one outdated status-panel assertion, which was updated and its group rerun green; cargo fmt, the clippy gate and just docs-check pass.

## Dependencies

- **Depends on:** [bob-cli-13q.1.10](bob-cli-13q.1.10.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13q.1.12](bob-cli-13q.1.12.md) ◐ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13q.1.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.11/README.md) | [bob-cli-13q.1.11](bob-cli-13q.1.11.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`06be4c1`](https://github.com/bobs-org/bob-cli/commit/06be4c18d7d0e86cf2cfa2030c66bb2b159e137a) | feat(refs): queue the reading task of a reference that a server files | [bob-cli-13q.1.11](bob-cli-13q.1.11.md) | 2026-12-23 09:14:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13q.1.10][1] | See boundary with next phase | 1 |
| read-by | [agent:bob-cli-13q.1.11][2] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-13q.1.12][3] | Need the notes earlier phases left for the drill | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.10/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.11/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.1.12.md

<!-- sase:referenced-by:end -->
