# Bead: bob-cli-18w.1.6 — Demote planner, refusals, and contract

[Bead Pages](../README.md) / [bob-cli-18w.1](bob-cli-18w.1.md) / bob-cli-18w.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-18w.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-18w.plan.md) · **Assignee:** `bob-cli-18w.1.6` · **Size:** medium
**Created:** 2026-12-27 13:49:17 EST · **Closed:** 2026-12-27 17:05:17 EST
**Plan:** [202612/nested\_block\_ids.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/nested_block_ids.md)

## Description

demote-plan: write docs/task-demote.md and the pure planner that moves a task back to its row or under a chosen task with its IDs, including every refusal and shared vectors.

## Notes

[2026-12-27T22:04:14Z · bob-cli-18w.1.6] PROPOSED FOLLOW-UP: Promoting a row takes text out of its inline code — bob task split drops bracketed fields even inside backticks (SPLIT_INLINE_FIELD_RE in src/native/task_split/plan.rs), so "Write `[priority:: high]` down" becomes "Write `` down". A row whose words hold #task in inline code also leaves a [>] row whose link text contains #task, so Tasks reads that row as a task and not as a requirement, and demoting then answers demote_no_home. A note like that is refused as split_already_task. Found by the promote-then-demote property test; docs/task-demote.md section 4 states the limit on fields.

[2026-12-27T22:04:20Z · bob-cli-18w.1.6] FOR bob-cli-18w.1.7: plan_task_demote (src/native/task_demote/) is pure and returns postimages, write_order (the row note first, the old note last), home, dropped, renamed_block_ids and repaired_files. RenameRecord and RepairedFile serialize as camelCase, so map them to the snake_case keys that split reports, as outcome() in task_demote/tests.rs does. The planner removes the LINKED FROM line of the task but settles nothing: the command has to settle mirrors in the notes it touched. Remove the cfg_attr allow(dead_code) on mod task_demote in src/native.rs and the two allow(unused_imports) in task_demote/mod.rs once the command calls it. Links to docs/task-demote.md from the split, merge and requirements pages are still to be added. A link outside ## Pomodoros in a daily note, such as a ## Snoozed row, does not stop a demote and will then open a requirement.

[2026-12-27T22:05:17Z · bob-cli-18w.1.6] docs/task-demote.md is the contract, and plan_task_demote in src/native/task_demote/ plans one demote from a snapshot: back to its [>] row, --into a task, or --row for an exact row. 66 vectors (DM01-DM66), each read against the contract, cover every home, every part of a task and all 27 refusal codes; a test checks that each documented code has one. Two property tests promote and then demote generated branches and get the same bytes. Move and split now share carry_between_notes, and merge exports its source checks, so nothing is copied; their own tests pass unchanged. Verified: sase tool run check passed. In just docs-check every stage before the unit tests passed; those then failed on the contract-list snapshot, which I updated, and the whole unit suite passed (449). The planner has no caller until bob-cli-18w.1.7. One follow-up about split and inline code is noted.

## Dependencies

- **Depends on:** [bob-cli-18w.1.1](bob-cli-18w.1.1.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-18w.1.7](bob-cli-18w.1.7.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-18w.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.6/README.md) | [bob-cli-18w.1.6](bob-cli-18w.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`97863ca`](https://github.com/bobs-org/bob-cli/commit/97863cafccac805a0bf2fbeda3a9f8c51535b0f9) | feat(tasks): plan turning a task back into a requirement or note | [bob-cli-18w.1.6](bob-cli-18w.1.6.md) | 2026-12-27 17:06:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-18w.1.6][1] | Check for changes to my phase before finishing | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.6/README.md

<!-- sase:referenced-by:end -->
