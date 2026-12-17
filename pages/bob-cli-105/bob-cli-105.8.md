# Bead: bob-cli-105.8 — One-write, one-undo recurring Done in the active editor

[Bead Pages](../README.md) / [bob-cli-105](README.md) / bob-cli-105.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9h.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9h.plan.md) · **Assignee:** `bob-cli-105.8` · **Size:** medium
**Created:** 2026-12-16 10:42:06 EST · **Closed:** 2026-12-16 20:25:40 EST
**Plan:** [202612/recurring\_task\_continuity.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recurring_task_continuity.md)

## Description

close_transaction: add api.taskRecur.commitClose, which composes the plan, closed_at, and settle into one CM6 transaction (or a preimage-checked vault.process). Switch every active-editor managed Done on recurring rows away from the Tasks command, and add the close notice, the per-gesture guard, and the reopen reversal.

## Notes

[2026-12-17T01:25:11Z · bob-cli-105.8] PROPOSED FOLLOW-UP: bob-navigation-hotkeys bundle 6035521 exceeds ceiling 6007435 by 28086 — present on origin/master after chain-display (945ae687); this phase did not edit nav

[2026-12-17T01:25:18Z · bob-cli-105.8] PROPOSED FOLLOW-UP: test-navigation-goto-task-uri and test-navigation-open-notes-uri expect only bob-goto-task and bob-open-notes, but nav onload also registers bob-ref (bob-cli-10a.1); reproduces without this phase

[2026-12-17T01:25:25Z · bob-cli-105.8] PROPOSED FOLLOW-UP: api.taskLinks typed keystrokes p95 12.0ms vs 12ms budget — load-sensitive on apollo, previously noted on bob-cli-z1.4; not caused by this phase

[2026-12-17T01:25:40Z · bob-cli-105.8] Shipped api.taskRecur.commitClose / commitReopenReversal (one CM6 undo or preimage-checked vault.process, 350ms preimage guard, close notice, contract refusals). Cycler active-editor Done/reopen on recurring rows (completeTaskAtCursor, Ctrl+Enter, single-row Alt+]) uses commitClose and never Tasks; completeTaskLineText still refuses (A4); counted-range first-line still Tasks. Verified: 160 stays 1000 lines; phase tests 171/171 then 188/189 after rebase onto 945ae687 (only nav budget leftover); docs-check passed; ledger 1.187.41 and cycler 1.67.2 synced. Clean-tree leftovers recorded as PROPOSED FOLLOW-UP (nav ceiling, extra bob-ref protocol, taskLinks p95 12.0ms).

## Dependencies

- **Blocks:** [bob-cli-105.10](bob-cli-105.10.md) ✓ · ⧖ 2026-12-16
- **Depends on:** [bob-cli-105.7](bob-cli-105.7.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-105.9](bob-cli-105.9.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-105.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.8/README.md) | [bob-cli-105.8](bob-cli-105.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@d24453f`](https://github.com/bobs-org/bob-plugins/commit/d24453f9b68d743328492e722ced9d68da94aa2d) | feat(task-recur): close recurring tasks in one undo | [bob-cli-105.8](bob-cli-105.8.md) | 2026-12-16 20:27:13 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-105.10][1] | Need sibling phase status before implementing honest_cancel | 1 |
| read-by | [agent:bob-cli-105.8][2] | Need the phase scope and current notes before rebuild | 5 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.10/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.8/README.md

<!-- sase:referenced-by:end -->
