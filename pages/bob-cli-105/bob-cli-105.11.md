# Bead: bob-cli-105.11 — Date-anchored chain chips, traveling-drawer marks, and the recurrence header

[Bead Pages](../README.md) / [bob-cli-105](README.md) / bob-cli-105.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9h.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9h.plan.md) · **Assignee:** `bob-cli-105.11` · **Size:** medium
**Created:** 2026-12-16 10:42:07 EST · **Closed:** 2026-12-16 20:14:58 EST
**Plan:** [202612/recurring\_task\_continuity.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recurring_task_continuity.md)

## Description

chain_display: render `↗ recurred from [✓ Dec 1]` and `↙ recurred to [? Jan 1]` chips with hover detail and archive-safe jumps. Add the repeat notch on traveling drawers and the muted `once` pill, and replace the Task Card recurrence line with `↻ <rule> · next <date> · last ✓ <date>`.

## Notes

[2026-12-17T01:14:35Z · bob-cli-105.11] PROPOSED FOLLOW-UP: docs lint word budgets already over on docs/develop/plugins/plugin-apis.md (9755/8000) and docs/reference/plugins/task-status-cycler.md (6024/6000); unrelated to chain_display, fails on clean tree too

[2026-12-17T01:14:44Z · bob-cli-105.11] PROPOSED FOLLOW-UP: test-ledger-tools-task-tags.cjs cargo-spawn case times out in slow workspaces (spawnSync cargo ETIMEDOUT); environmental, unrelated to chain_display

[2026-12-17T01:14:58Z · bob-cli-105.11] chain_display done: date-anchored recurred from/to chips with status glyph, close-minute + Notes hover, archive-safe linktext, and is-chain hook (146+146a); repeat notch on traveling drawers + muted once pill with mark-ink styles (264+styles); Task Card header is now '↻ <describe> · next <date> · last <sym> <date>' from api.taskRecur + relation index, last omitted with no chain (142c+320/321/310/350). 16 new unit tests pass; relation-chips, block-marks x4, task-card x6, anatomy, twin-copy suites green; build:check + docs inventory pass; bob plugins sync done. Pre-existing failures noted, not caused here: plugins/bob-cli docs word-budget lint on two untouched files, and a cargo-spawn timeout in task-tags test.

## Dependencies

- **Blocks:** [bob-cli-105.13](bob-cli-105.13.md) ✓ · ⧖ 2026-12-16
- **Depends on:** [bob-cli-105.7](bob-cli-105.7.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-105.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.11/README.md) | [bob-cli-105.11](bob-cli-105.11.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`316a4f8`](https://github.com/bobs-org/bob-cli/commit/316a4f8437bd29364018c0189ccb401b5ad9dde5) | docs(blocked-marks): record the recurrence header line | [bob-cli-105.11](bob-cli-105.11.md) | 2026-12-16 20:16:53 EST |
| bob-plugins | [`bob-plugins@945ae68`](https://github.com/bobs-org/bob-plugins/commit/945ae687a85508bed3fbba0966ad25e92b539fb7) | feat(chain-display): date-anchored chain chips, drawer repeat notch, once pill, recurrence header | [bob-cli-105.11](bob-cli-105.11.md) | 2026-12-16 20:17:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-105.10][1] | Need sibling phase status before implementing honest_cancel | 1 |
| read-by | [agent:bob-cli-105.11][2] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.10/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.11/README.md

<!-- sase:referenced-by:end -->
