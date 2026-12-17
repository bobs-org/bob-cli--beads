# Bead: bob-cli-105.10 — Task Card Skip and Stop and honest recurring copy across navigation hotkeys

[Bead Pages](../README.md) / [bob-cli-105](README.md) / bob-cli-105.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9h.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9h.plan.md) · **Assignee:** `bob-cli-105.10` · **Size:** medium
**Created:** 2026-12-16 10:42:07 EST · **Closed:** 2026-12-16 21:17:40 EST
**Plan:** [202612/recurring\_task\_continuity.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recurring_task_continuity.md)

## Description

honest_cancel: add the Task Card `x` two-mode stage (Skip this occurrence or Stop repeating). Replace every "cancelled with Obsidian Tasks" message, route relation complete effects through commitClose, keep batch and roll paths refusing honestly, and update the RECURRING walk notice.

## Notes

[2026-12-17T02:17:16Z · bob-cli-105.10] PROPOSED FOLLOW-UP: just check rust capture::task_complete::refusals_leave_the_vault_intact still expects “repeats; complete recurring tasks in Obsidian” for undated !sase:water; the planner now names the missing date — 105.13 leftover from 105.8, not this phase’s JS Skip/Stop path

[2026-12-17T02:17:23Z · bob-cli-105.10] PROPOSED FOLLOW-UP: just docs-check lint fails on mounted docs/reference/plugins/task-status-cycler.md (6044/6000 words); tracked by bob-cli-zb; this phase did not edit that page

[2026-12-17T02:17:40Z · bob-cli-105.10] Task Card x on a single open recurring row opens Skip/Stop (Skip default Enter, Stop explicit, optional reason, q/Ctrl+[ mirror Esc) through api.taskRecur.commitClose. Batch/roll/relation-cancel still refuse with “Repeats — skip or stop it from the Task Card (Ctrl+Shift+P x)”. Relation complete on a recurring source uses planClose(Done) when Ledger Tools is present. RECURRING walk notice includes Ctrl+Shift+P x skip/stop. Verified: plugin navigation skip/stop, cancel-log, roll-decay, freshness, relation-links, relation-complete-writer, and task-cancel vector tests (281 pass); rust native::task_cancel 23 pass; bob plugins sync deployed bob-navigation-hotkeys; epic-symbols none. just check rust capture::task_complete::refusals_leave_the_vault_intact and docs-check task-status-cycler.md budget are pre-existing (see PROPOSED FOLLOW-UP notes).

## Dependencies

- **Blocks:** [bob-cli-105.12](bob-cli-105.12.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-105.13](bob-cli-105.13.md) ◐ · ⧖ 2026-12-16
- **Depends on:** [bob-cli-105.8](bob-cli-105.8.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-105.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.10/README.md) | [bob-cli-105.10](bob-cli-105.10.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b928fa3`](https://github.com/bobs-org/bob-cli/commit/b928fa33885273ac8597799c1ebcd6e45e3577a8) | docs(recurring): name Task Card Skip/Stop in walk and cancel copy | [bob-cli-105.10](bob-cli-105.10.md) | 2026-12-16 21:19:10 EST |
| bob-plugins | [`bob-plugins@d678867`](https://github.com/bobs-org/bob-plugins/commit/d67886737828742c672c2e1b3d4508242520d3ed) | feat(nav): add Task Card Skip/Stop for recurring tasks | [bob-cli-105.10](bob-cli-105.10.md) | 2026-12-16 21:19:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-105.10][1] | Need notes, remaining work, and design file path | 5 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.10/README.md

<!-- sase:referenced-by:end -->
