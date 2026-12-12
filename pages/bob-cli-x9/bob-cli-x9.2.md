# Bead: bob-cli-x9.2 — Reconcile keeps authored notes under a cancelled task's link

[Bead Pages](../README.md) / [bob-cli-x9](README.md) / bob-cli-x9.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6i.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6i.plan.md) · **Assignee:** `bob-cli-x9.2` · **Size:** medium
**Created:** 2026-12-12 10:11:58 EST · **Closed:** 2026-12-12 11:25:07 EST
**Plan:** [202612/ten\_bug\_beads.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ten_bug_beads.md)

## Description

reconcile-keeps-notes: stop `bob task reconcile` from deleting authored notes and prose with a cancelled task's Pomodoro link (bob-cli-v8).

## Notes

[2026-12-12T16:24:34Z · bob-cli-x9.2] PROPOSED FOLLOW-UP: direct cancel and deferral still delete authored notes under a dedicated Pomodoro link — prune_daily (src/native/task_cancel/prune.rs) removes the bullet with its whole subtree for Task Card cancel, cancel labels, and the project cancel cascade, and the bob-plugins deferral prune does the same. bob task reconcile now keeps those notes, so the two disagree. Left alone here per direct_cancel_notes = no; docs/projects.md and docs/task-status-hooks.md now state the difference.

[2026-12-12T16:24:39Z · bob-cli-x9.2] PROPOSED FOLLOW-UP: direct cancel can break a list marker — remove_token_and_normalize_gap (src/native/task_cancel/prune.rs) trims the space before the removed link even when that space belongs to the list marker, so "- [[a#^x]], [[b#^y]]" becomes "-, [[b#^y]]". That line is no longer a list item, so the surviving live link stops counting. Found by reading the code, not reproduced. Reconcile is not affected.

[2026-12-12T16:24:44Z · bob-cli-x9.2] PROPOSED FOLLOW-UP: indented text that is not a list item is still lost — blocked-link consumption and the canceled-link pass (src/native/task_status_hooks/structure.rs) both keep a link-only bullet only when it has a child list item, so a continuation paragraph directly under the bullet goes with it. This matches the plan table for this phase; decide whether such text should count as an authored note.

[2026-12-12T16:24:49Z · bob-cli-x9.2] PROPOSED FOLLOW-UP: completed-link dedupe deletes prose — in plan_structural_changes (src/native/task_status_hooks/structure.rs) a childless bullet such as "wrote it up in [[proj#^done]]" under a later open Pomodoro is deleted whole when the destination entry already links that task. The check looks only at links, not at other text on the line. Existing behavior, unrelated to canceled links; lines that lose a canceled link in the same pass are already guarded.

[2026-12-12T16:25:07Z · bob-cli-x9.2] bob task reconcile and task completion now keep authored notes, prose, and live sibling links when a Pomodoro link's task is canceled. removed_canceled_references[] gained action (removed, token_removed, notes_kept). Live links that survive count toward Next again. Two new CLI regression tests failed before the fix and pass after; unit tests cover nested, moving, struck, CRLF, and fallback-text cases, each with a no-op second pass. Updated the help text, docs/task-status-hooks.md, and both passages in docs/projects.md. prune_daily, its vectors, and bob-plugins are untouched per direct_cancel_notes = no. just check exits 0 and just docs-check passes locally; remote CI has not run yet because it needs the pushed commit. No epic symbols. Closed bob-cli-v8; four PROPOSED FOLLOW-UP notes left for the land agent.

## Dependencies

- **Depends on:** [bob-cli-x9.1](bob-cli-x9.1.md) ✓ · ⧖ 2026-12-12
- **Blocks:** [bob-cli-x9.3](bob-cli-x9.3.md) ✓ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-x9.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.2/README.md) | [bob-cli-x9.2](bob-cli-x9.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c137627`](https://github.com/bobs-org/bob-cli/commit/c137627bdd496ca0d8363116491c50d1fa3f9a65) | fix(reconcile): keep notes under a canceled task's Pomodoro link | [bob-cli-x9.2](bob-cli-x9.2.md) | 2026-12-12 11:26:13 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x9.2][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.2/README.md

<!-- sase:referenced-by:end -->
