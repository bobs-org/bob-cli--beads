# Bead: bob-cli-152.1.2 — Merging a reading task into a section links it

[Bead Pages](../README.md) / [bob-cli-152.1](bob-cli-152.1.md) / bob-cli-152.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-152.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-152.plan.md) · **Assignee:** `bob-cli-152.1.2` · **Size:** medium
**Created:** 2026-12-23 14:47:55 EST · **Closed:** 2026-12-23 18:48:05 EST
**Plan:** [202612/transfer\_tasks\_into\_notes\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/transfer_tasks_into_notes_1.md)

## Description

readings: bob-cli feat(task-merge)! adding the `linked` outcome, so a reading task sent to a note section leaves one link bullet and stays open; gated by readings.

## Notes

[2026-12-23T23:09:48Z · bob-cli-152.1.2] For phase capture: a reading sent to an area or project section reports outcome `linked`. This phase adds no `transfer_copy` for it, so capture must emit that field for `linked` as well as `merged`. MergeRecord.is_reading (not serialized) tells readings from tasks.

[2026-12-23T23:10:09Z · bob-cli-152.1.2] For phase menu: the `>` source picker (capture_complete/transfer_assist.rs, filter_source_tasks and mergeable_source_details) still hides a book `^prj` with open chapters, and other sources it thinks cannot be cancelled. Typed by hand, those readings now link into a section, so the picker should offer them there.

[2026-12-23T23:10:21Z · bob-cli-152.1.2] By design: closed and recurring readings can be linked into a section, because those refusals only protect a source from being cancelled. A reading that an earlier Bob cancelled into the same section stays `unchanged`, found by its Cancel Log. No before/after bench was taken: scripts/dev/bench_capture has no `>` lane yet, and drafts without a merge only gain a match arm.

[2026-12-23T23:10:33Z · bob-cli-152.1.2] PROPOSED FOLLOW-UP: a repeated merge into a section names the typed selector, not the heading — `bob task merge -i dev -s notes` says “Already merged into “notes”” where the first run said “Notes”, because target_descriptor in task_merge/plan.rs only knows the real heading when something is written. Older than this phase; affects tasks and readings.

[2026-12-23T23:47:44Z · bob-cli-152.1.2] PROPOSED FOLLOW-UP: flaky timing test — capture_pomodoros_agenda::tests::september_shaped_vault_finishes_fast asserts 250 ms of wall time and took 598 ms at load average ~25, then passed 3 of 3 alone (0.13–0.17 s). This phase does not touch that code.

[2026-12-23T23:48:05Z · bob-cli-152.1.2] A reading task sent to a note section is linked, not merged: outcome `linked`, one bullet with its own reference link, source bytes unchanged, `unchanged` on a repeat, `notes_kept` info line. Tasks, drawers, `<`, relation labels, and moves are unchanged. Verified: `sase tool run check` passed on base 13b4cd9f4 (run 89cd4d89). After fast-forwarding to e5b7ee521 with no conflicts, reran 3098 CLI tests (all pass), 3424 library tests (one load-sensitive timing test in untouched agenda code failed, then passed 3 of 3 alone), and `just docs-check` (pass); clippy was not rerun on that base. A scratch vault dry run, live run, and repeat behaved as documented. No bench before/after was taken. glossary:task-merge corrected.

## Dependencies

- **Blocks:** [bob-cli-152.1.3](bob-cli-152.1.3.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-152.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.2/README.md) | [bob-cli-152.1.2](bob-cli-152.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`48231f4`](https://github.com/bobs-org/bob-cli/commit/48231f489ccef9c6554baa896c6687781b342d24) | feat(task-merge)!: link a reading task sent to a note section | [bob-cli-152.1.2](bob-cli-152.1.2.md) | 2026-12-23 18:49:45 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-152.1.2][1] | Check for changes and notes before finishing the phase | 4 |
| read-by | [agent:bob-cli-152.1.3][2] | What the previous phase landed and noted | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.3/README.md

<!-- sase:referenced-by:end -->
