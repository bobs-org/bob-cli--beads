# Bead: bob-cli-y6.10.1.3 — Project cascades and merges stamp one minute

[Bead Pages](../README.md) / [bob-cli-y6.10.1](bob-cli-y6.10.1.md) / bob-cli-y6.10.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.10.md) · **Assignee:** `bob-cli-y6.10.1.3` · **Size:** medium
**Created:** 2026-12-15 05:08:23 EST · **Closed:** 2026-12-15 08:16:40 EST
**Plan:** [202612/rust\_close\_writers.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/rust_close_writers.md)

## Description

project-merge-close-minutes: give `bob projects cancel` and every project-cancel cascade one shared closed_at minute, stamp task-merge retirements from `bob task merge` and capture merges, pin reopen and restore stripping end to end, and finish the docs/task-instants.md Rollout.

## Notes

[2026-12-15T13:16:13Z · bob-cli-y6.10.1.3] PROPOSED FOLLOW-UP: the lifecycle settle after a capture / bob task relate cancel of a ^prj leaves its cascaded residents ungrouped — pre-existing (reproduced with the base binary at 4d965c3f): `bob task relate --offline -l "duplicate of" -t target:tgt source:prj` on a project note with `## Tasks` / `- [ ] #task Resident ^resident` cancels the resident but leaves it above `### Done & Canceled` and the Tasks stats strip still reads `⚪ 1 open` / `🟢 1 done/canceled`; only the ^prj moves under Done & Canceled (tests/cli/task_relate.rs cancel_label_on_project_settles_lifecycle_after_relation_commit shows it). The settle should re-run the Tasks-section grouping/strip for the rows it takes.

[2026-12-15T13:16:18Z · bob-cli-y6.10.1.3] PROPOSED FOLLOW-UP: a capture or bob task relate cancel label on a ^prj stamps the ^prj with the draft clock but its residents with the post-commit lifecycle settle's own clock (projects sync_engine samples current_datetime_for_tick_boundary again), so across a minute boundary the ^prj and its cascaded rows can carry different closed_at minutes (their Cancel Log stamps already used the settle clock before this epic). decisions:task-log-entries-are-stamped-at-write wants one clock per gesture: consider threading the draft now into the immediate settle (later projects sync / vault-maintenance cascades of an Obsidian-cancelled ^prj correctly keep their own run minute).

[2026-12-15T13:16:40Z · bob-cli-y6.10.1.3] Project cascades and merges now stamp one closed_at minute. Some(now) at projects/gesture.rs cancel_pre_edit (the now behind stamp) and sync_engine pure_plan_over CascadeInput (the run clock), so bob projects cancel stamps the ^prj, every open resident, and open sub-project ^prj with one minute equal to each Cancel Log stamp; a later projects sync / settle cascade of a ^prj cancelled elsewhere stamps its rows with its own run minute; recurring residents cancel date-only via the helper gate. MergeContext.close_minute = Some(now) in task_merge/command.rs (bob task merge), capture/relations_merge.rs (merge labels) and capture/transfer.rs (> merges and < merge-ins; draft clock). project_cancel vector runner untouched (None); no shared fixture changed. Reopen report human text now drops the stripped [closed_at::] (display_restored_text). Tests (exact bytes, minute clocks, freshness list shows no task_time_*/closed_at_on_open_task lint): cancel_reopen.rs cancel_stamps_one_minute_that_reopen_strips (whole Alpha/Kid bytes; dry==real write_images; pre-closed ^d4 and a row completed on its own after the cancel keep their own minutes; recurring resident date-only; reopen strips every restored row and the ^prj); sync.rs projects_sync_cascade_stamps_the_sync_minute (^prj cancelled 09:05 keeps its minute, cascade rows get the 12:00 sync minute); task_merge.rs merge_stamps_the_retired_source_with_the_run_minute (task and section merges, Cancel Log stamp agrees, recurring/closed sources still refused, dry merges == real); close_minutes.rs capture_merges_stamp_the_retired_source (label, >, < — umbrella created_at and source closed_at share the minute); task_move.rs restore_reopen_strips_the_close_minute_end_to_end (bob task restore -r strips, plain restore keeps). Updated 5 cascade expectations (projects cancel/sync, capture relations_cancel, task_relate) to exact stamped bytes. Docs: task-instants Rollout bullet extended (project cancels/cascades, sync cascades, merges, reopen/restore strips, date-only Rust closes) and merge retirement added to the witness table; projects.md byte examples and cancel/reopen/restore prose plus CLI long help; task-merge.md S line. just check green (fmt, clippy, all tests), just docs-check green, just docs-gen no golden change. Bench (athena ~/bob, bench_capture -r 7, A/B release 4d965c3f vs this change) p50 ms: parse-plain 7.3->7.1, parse-typed 9.8->9.6, complete-plus 155.9->167.6, complete-at 219.4->207.9, complete-bang 101.7->94.6, dry-run-plain 12.0->11.8, dry-run-routed 18.9->18.9, dry-run-typed 22.4->21.3, dry-run-start 19.2->19.2, dry-run-link 25.4->25.5, capture-related 338.3->341.4, capture-targets 220.7->218.9, parse-after-commit 7.2->7.1; all within noise with identical bytes/rows (only merge commit paths changed). Documented byte examples changed, so the commit is marked !.

## Dependencies

- **Depends on:** [bob-cli-y6.10.1.2](bob-cli-y6.10.1.2.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.10.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.3/README.md) | [bob-cli-y6.10.1.3](bob-cli-y6.10.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`de1feca`](https://github.com/bobs-org/bob-cli/commit/de1fecac68c49d86255e6725cf4177198db85da2) | feat(projects)!: stamp project cascades and task merges with one closed\_at minute | [bob-cli-y6.10.1.3](bob-cli-y6.10.1.3.md) | 2026-12-15 08:17:45 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.10.1.2][1] | Check sibling phase state since it's in progress | 1 |
| read-by | [agent:bob-cli-y6.10.1.3][2] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-y6.10.1.land][3] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-y6.land][4] | Need grandchild phase notes to confirm follow-up triage | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md

<!-- sase:referenced-by:end -->
