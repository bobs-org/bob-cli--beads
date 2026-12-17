# Bead: bob-cli-104.3 — Stop unattended reconcile from deleting prose lines and continuation paragraphs

[Bead Pages](../README.md) / [bob-cli-104](README.md) / bob-cli-104.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.61.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.61.plan.md) · **Assignee:** `bob-cli-104.3` · **Size:** medium
**Created:** 2026-12-16 09:14:41 EST · **Closed:** 2026-12-16 10:54:48 EST
**Plan:** [202612/ranked\_beads\_fix\_train.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ranked_beads_fix_train.md)

## Description

reconcile-keeps-prose: in task_status_hooks/structure.rs, delete duplicate completed links only on dedicated bullets and keep nonblank indented continuation text as authored notes (bob-cli-xd, bob-cli-xc), with docs and test updates.

## Notes

[2026-12-16T15:54:26Z · bob-cli-104.3] Phase reconcile-keeps-prose done (uncommitted workspace changes; land agent to integrate). Beads: bob-cli-xd (duplicate completed prose link deleted whole line) and bob-cli-xc (indented continuation paragraphs deleted with canceled/blocked bullets). Decisions: xd_mixed_line=strike (strike duplicate in place, keep sentence/other links/children, entry stays). Files: src/native/task_status_hooks/structure.rs (dedicated-only duplicate deletion in plan_duplicate_line_removals + plan_structural_changes dedupe; move pinned when a completed duplicate sits in destination; canceled pass and bullet_has_child treat any nonblank indented child as authored note; shared-~~ strip on canceled NotesKept), src/native/task_status_hooks/tests/structure.rs (updated 6 old whole-line-deletion expectations; added 6 regressions: xd strike-in-place, xd+live second link, xc canceled paragraph, xc blank-only still removed CRLF, xc blocked paragraph no-final-newline; each asserts second-run identical), docs/task-status-hooks.md (dedicated-only duplicate rule, strike-in-place, continuation paragraphs keep notes in cancel+blocked tables, dedicated-only JSON example + removed_duplicate_lines semantics). Failing-before: after code fix but before test updates, 6 structure tests failed pinning old behavior (deleted_conflict expected [4,8] got [6]; full_line_deletion expected 1 removal got 0; duplicate_deleted_lines expected 1 removal got 0; entries_emptied expected [6] got []; canceled_link_only expected Removed for line 11 got NotesKept; canceled_links_compose moved prose to Completed, now stays in Future struck). Passing-after: cargo test task_status_hooks::tests::structure 51 passed; cargo test task_status_hooks 196 passed; cargo test task_complete 269 passed + retirement 12 passed; just docs-check passed (449 passed 1 skipped); cargo clippy workspace no denied errors; cargo fmt clean. Full just check exceeds 9-min single-turn limit (timed out at 540s mid-suite); land agent owns integrated just check + just docs-check on landing SHA. No new JSON field: struck_completed_references already reports struck duplicates; removed_duplicate_lines lists only real dedicated deletions.

[2026-12-16T15:54:48Z · bob-cli-104.3] Verified: 51 structure + 196 task_status_hooks + 269 task_complete tests pass; just docs-check passes; clippy/fmt clean. xd strike-in-place and xc continuation-paragraph keeps land per decisions:xd_mixed_line=strike. Full just check exceeds single-turn 9-min limit; land agent re-proves on landing SHA. Changes uncommitted in workspace (3 files) for land integration.

## Dependencies

- **Depends on:** [bob-cli-104.2](bob-cli-104.2.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-104.4](bob-cli-104.4.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-104.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.3/README.md) | [bob-cli-104.3](bob-cli-104.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`1c06907`](https://github.com/bobs-org/bob-cli/commit/1c0690796b6e3e606b659e890efe85bdef59f935) | fix(reconcile): keep prose lines and continuation paragraphs on unattended reconcile | [bob-cli-104.3](bob-cli-104.3.md) | 2026-12-16 10:56:29 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-104.3][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-104.5][2] | Check prior evidence and planned ownership for the two task_status_hooks assertions found while verifying 104.5 | 1 |
| read-by | [agent:bob-cli-104.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-104.land.md

<!-- sase:referenced-by:end -->
