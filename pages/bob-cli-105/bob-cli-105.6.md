# Bead: bob-cli-105.6 — Recurring lints and tidy stripping of leaked per-occurrence fields

[Bead Pages](../README.md) / [bob-cli-105](README.md) / bob-cli-105.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9h.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9h.plan.md) · **Assignee:** `bob-cli-105.6` · **Size:** small
**Created:** 2026-12-16 10:42:06 EST · **Closed:** 2026-12-16 15:25:15 EST
**Plan:** [202612/recurring\_task\_continuity.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recurring_task_continuity.md)

## Description

recurring_lints: add the recurring_invalid_rule, recurring_stale_fields, and report-only recurring_recipe_stranded freshness warnings, teach bob task tidy to strip leaked fresh/keeps/unblocked/created_at from open recurring rows, and document all of them.

## Notes

[2026-12-16T20:24:59Z · bob-cli-105.6] PROPOSED FOLLOW-UP: just check is red on clean HEAD 8f8412d1 — lib rewrite_draft_leaves_backslash_directive_alias_literal and rewrite_draft_leaves_item_start_backslash_literal (ExpandSigilAlias vs None; related closed bob-cli-sz); cli editor_lead_wire_bytes_cover_the_worked_table (lead_wire null vs Fix insertion); cli task_status_hooks_prunes_duplicate_lines_before_dependency_sync (0 vs 1) and task_status_hooks_syncs_fixture_and_is_idempotent (3 vs 2; related closed bob-cli-s8.3.1.4). Reproduced identically with this phase stashed. Close anyway per phase instructions.

[2026-12-16T20:25:15Z · bob-cli-105.6] Added Rust-only freshness warnings recurring_invalid_rule, recurring_stale_fields, and report-only recurring_recipe_stranded; bob task tidy strips leaked fresh/keeps/unblocked/created_at from open recurring rows (JSON stale_fields). Documented in freshness.md, recurring-tasks.md, task-requirements.md, task-instants.md, json-outputs.md. Verified: cargo fmt; clippy just-check gates; lib native::task_tidy (23); cli list_reports_recurring_rule_stale_and_stranded_lints; cli open_recurring_rows_strip_leaked_occurrence_fields; just docs-gen and just docs-check. just check failed 5 tests that reproduce identically on clean HEAD 8f8412d1 (see PROPOSED FOLLOW-UP). Also stripped needless_borrow in spawn.rs so clippy::needless_borrow is green. No memory edits. Did not close parent bob-cli-105.

## Dependencies

- **Blocks:** [bob-cli-105.13](bob-cli-105.13.md) ✓ · ⧖ 2026-12-16
- **Depends on:** [bob-cli-105.3](bob-cli-105.3.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-105.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.6/README.md) | [bob-cli-105.6](bob-cli-105.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`7909f7d`](https://github.com/bobs-org/bob-cli/commit/7909f7d258be0998b981fc2be5e540d9698b87c7) | feat(freshness): add recurring lints and strip leaked occurrence fields | [bob-cli-105.6](bob-cli-105.6.md) | 2026-12-16 15:27:02 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-105.6][1] | Need notes for earlier remaining work | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.6/README.md

<!-- sase:referenced-by:end -->
