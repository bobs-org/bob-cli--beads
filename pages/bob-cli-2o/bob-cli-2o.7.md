# Bead: bob-cli-2o.7 — bob-plugins: Bob Ledger Tools plan view, \`bob-plan\` block, and public API

[Bead Pages](../README.md) / [bob-cli-2o](README.md) / bob-cli-2o.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.38` · **Assignee:** `bob-cli-2o.7` · **Size:** medium
**Created:** 2026-09-29 18:09:56 EDT · **Closed:** 2026-09-29 19:13:27 EDT
**Plan:** [202609/pomodoro\_plan\_budget\_now\_tag.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202609/pomodoro_plan_budget_now_tag.md)

## Description

ledger-plan-view: mirror the plan-budget definition in bob-ledger-tools; render a live ```` ```bob-plan ```` block (PLAN and NOW chips, today's themes with the highlight starred, and lint lines); and expose a versioned `api` (caps, planBudget, nowBudget) for the dash and the other plugins.

## Notes

[2026-09-29T23:12:56Z · bob-cli-2o.7] PROPOSED FOLLOW-UP: vault on apollo was missing .obsidian/plugins/bob-ledger-tools (and also lacks bob-project-tasks, bob-vim-surround, task-status-cycler); this phase synced ledger-tools, rollout should confirm the full set

[2026-09-29T23:13:27Z · bob-cli-2o.7] ledger-plan-view done in bob-plugins: computePlanBudget/parsePlanCaps/hasNowTag/nowBudgetFromTasks mirror docs/plan.md (all 7 conformance vectors pass), live bob-plan block with PLAN/NOW chips + themes + lints and styles.css, versioned api {version:1,caps,planBudget,nowBudget} documented in README, manifest 1.4.0->1.5.0, new scripts/test-ledger-tools-plan-budget.cjs (23 tests) registered; npm test 781 pass, validate 6/6, deployed via bob plugins sync -p bob-ledger-tools (vault files match). No epic-symbols. Changes left uncommitted in bob-plugins working tree for the land agent.

## Dependencies

- **Depends on:** [bob-cli-2o.1](bob-cli-2o.1.md) ✓ · ⧖ 2026-09-29
- **Blocks:** [bob-cli-2o.10](bob-cli-2o.10.md) ✓ · ⧖ 2026-09-29
- **Blocks:** [bob-cli-2o.13](bob-cli-2o.13.md) ✓ · ⧖ 2026-09-29
- **Blocks:** [bob-cli-2o.9](bob-cli-2o.9.md) ✓ · ⧖ 2026-09-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-2o.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-2o.7/README.md) | [bob-cli-2o.7](bob-cli-2o.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@ddc01ac`](https://github.com/bobs-org/bob-plugins/commit/ddc01ac2a81f1b233e5dd6b6981bb52dbae01703) | feat(bob-ledger-tools): plan-budget mirror, live bob-plan block, and versioned api | [bob-cli-2o.7](bob-cli-2o.7.md) | 2026-09-29 19:15:43 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-2o.7][1] | Need the phase scope and design file | 2 |
| read-by | [agent:research.s.cdx][2] | Research bob-cli-2o implementation and closure evidence | 1 |
| read-by | [agent:research.s.cld][3] | Research report on what bob-cli-2o phases implemented and any deviations | 1 |
| read-by | [agent:research.s.grk][4] | Need phase close notes and what shipped for bob-cli-2o research | 1 |
| read-by | [agent:research.s.mus][5] | research bob-cli-2o epic phase scope for report | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-2o.7/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.s.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.s.cld/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.s.grk/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.s.mus/README.md

<!-- sase:referenced-by:end -->
