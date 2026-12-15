# Bead: bob-cli-y6.2 — One Rust close-field pair helper

[Bead Pages](../README.md) / [bob-cli-y6](README.md) / bob-cli-y6.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6r.plan.md) · **Assignee:** `bob-cli-y6.2` · **Size:** medium
**Created:** 2026-12-14 20:23:41 EST · **Closed:** 2026-12-14 20:54:31 EST
**Plan:** [202612/task\_birth\_close\_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_birth_close_minutes.md)

## Description

rust-close-helper: route every Rust writer and remover of `completion`/`cancelled` through one byte-identical pair helper so a later phase can add and strip `closed_at` in exactly one place.

## Notes

[2026-12-15T01:54:31Z · bob-cli-y6.2] Added src/native/task_close_fields.rs (CloseStatus; set_close, stamp_close_if_missing, insert_close_at; clear_close, clear_close_status, clear_close_fields, clear_close_if_dated) with a minute: Option<NaiveDateTime> param that every caller passes None. All writes funnel through private place_close_minute and all strips through strip_close_minute, the single hooks rust-close-writers fills in (place_close_minute currently debug_asserts None). Routed every site: tree finish_close_node, offer_close edit_done_root, settle plan_settle, gcal refile complete_row/reopen_row, gcal plan render_occurrence, task_cancel edit_source (reaches all 7 cancel callers), highlights stamp_close_date, ref_tasks stamp_close_date_any_id and render_ref_task_line, task_move reopen_task_root_line, projects reopen_pre_edit, project_cancel restore. Deleted add_or_replace_completion_field, remove_completion_fields, upsert_cancelled_date, remove_cancelled_fields, remove_cancelled_date_if_equal. Verified byte identity with a temporary differential test (verbatim legacy copies vs helper over ~3,100 awkward lines x every mark/variant, all equal; removed after) plus permanent golden tests in task_close_fields/tests.rs. Existing test expectations unchanged (two test files only re-pointed their calls). just check green (fmt, clippy gate, all test binaries).

## Dependencies

- **Blocks:** [bob-cli-y6.10](bob-cli-y6.10.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.2/README.md) | [bob-cli-y6.2](bob-cli-y6.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`32b6a89`](https://github.com/bobs-org/bob-cli/commit/32b6a8922c1b2569a66001f584acdf9ce8169240) | refactor(tasks): route every close-date write through one pair helper | [bob-cli-y6.2](bob-cli-y6.2.md) | 2026-12-14 20:55:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-y6.3][2] | Sibling rust phase may be reference for the JS consolidation | 2 |
| read-by | [agent:bob-cli-y6.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md

<!-- sase:referenced-by:end -->
