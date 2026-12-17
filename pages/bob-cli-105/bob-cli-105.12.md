# Bead: bob-cli-105.12 — Task Card \`r\` Repeat stage with live preview and skip missed runs

[Bead Pages](../README.md) / [bob-cli-105](README.md) / bob-cli-105.12

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9h.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9h.plan.md) · **Assignee:** `bob-cli-105.12` · **Size:** medium
**Created:** 2026-12-16 10:42:07 EST · **Closed:** 2026-12-16 22:04:15 EST
**Plan:** [202612/recurring\_task\_continuity.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recurring_task_continuity.md)

## Description

repeat_stage: bind Task Card `r` to a stage with presets, shorthand and full Tasks English input, a live next-three preview, a `when done` toggle, Ctrl+D to stop repeating, and a fast-forward past missed runs for overdue fixed-cadence rows.

## Notes

[2026-12-17T03:03:48Z · bob-cli-105.12] PROPOSED FOLLOW-UP: test-navigation-task-card-model.cjs recurring-cancel assertion expects cancel.enabled=false for [repeat:: weekly], but skip/stop (105.10) enables it; fails identically at d6788673

[2026-12-17T03:03:55Z · bob-cli-105.12] PROPOSED FOLLOW-UP: 4 more failures reproduce identically at d6788673 and are untouched by repeat_stage: goto-task-uri onload protocol, open-notes-uri onload protocol, task-instant-close-writers local-fallback date-only on recurring lines, task-type-identity file failure

[2026-12-17T03:04:02Z · bob-cli-105.12] PROPOSED FOLLOW-UP: docs:check word-budget lint fails on docs/develop/plugins/plugin-apis.md and docs/reference/plugins/task-status-cycler.md, neither touched by repeat_stage; per-file budgets imply pre-existing

[2026-12-17T03:04:15Z · bob-cli-105.12] Repeat stage shipped: Task Card r opens presets + free rule input with live next-three preview, when-done toggle, Ctrl+D stop, and fast-forward for overdue fixed-cadence rows; all commits settle in one undo. Verified: new repeat suite 17/17, nav+recur sweep 4633 pass with only the 5 failures that reproduce identically at d6788673 (recorded as follow-ups), npm run validate 12/12, docs inventory current, bob plugins sync deployed both mains to the vault.

## Dependencies

- **Depends on:** [bob-cli-105.10](bob-cli-105.10.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-105.13](bob-cli-105.13.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-105.12](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.12/README.md) | [bob-cli-105.12](bob-cli-105.12.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@bff5d71`](https://github.com/bobs-org/bob-plugins/commit/bff5d71ed0483672d675754872fc39b56bdefc94) | feat(nav): add Task Card Repeat stage with live preview and skip missed runs | [bob-cli-105.12](bob-cli-105.12.md) | 2026-12-16 22:05:31 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-105.10][1] | Need sibling phase status before implementing honest_cancel | 1 |
| read-by | [agent:bob-cli-105.12][2] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.10/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.12/README.md

<!-- sase:referenced-by:end -->
