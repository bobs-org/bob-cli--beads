# Bead: bob-cli-122.4 — Keep and show the machine in Obsidian

[Bead Pages](../README.md) / [bob-cli-122](README.md) / bob-cli-122.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.a1.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.a1.plan.md) · **Assignee:** `bob-cli-122.4` · **Size:** medium
**Created:** 2026-12-21 16:10:18 EST · **Closed:** 2026-12-21 18:42:35 EST
**Plan:** [202612/agent\_machine\_routing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_machine_routing.md)

## Description

plugins: teach every fence twin and recipe writer the machine name, then show the machine pill on the opener row, the recipe card, and the Delegate view.

## Notes

[2026-12-21T23:42:09Z · bob-cli-122.4] PROPOSED FOLLOW-UP: record machine ownership in memory while record_decisions=yes is authorized (decisions:task-owned-sase-blocks, decisions:capture-edits-sase-blocks, decisions, glossary); no plugins-phase step covers it

[2026-12-21T23:42:16Z · bob-cli-122.4] PROPOSED FOLLOW-UP: npm run docs-check fails on word budgets in docs/develop/plugins/plugin-apis.md, docs/reference/mac-capture/capture-panel.md, docs/reference/plugins/bob-navigation-hotkeys.md, none touched by this phase

[2026-12-21T23:42:35Z · bob-cli-122.4] Plugins keep and show the machine. Twins: fence/layout/writers twins parse sase @machine (mirror sase_opener.rs), expose machine on spans, refuse invalid openers; recipe writers thread options.machine with canonical lowercase openers and machine-only empty fences; canonical task_reqs + task_anatomy fixtures copied, vector runners pass machine. Delegate preset swaps and Edit keep the fence machine; Delegate banner shows the pill (dim athena ghost when armed and hostless). Recipe card badge pill, opener-row pill (Live Preview marker + Reading row attrs), all in machine hue with unknown-name warning; LSP still receives payload only. Manifests bumped (sase 0.2.0, nav 2.119.0, ledger 1.188.0, cycler 1.68.0, block-id 1.48.0, snippets 0.2.0) as the rollout build marker; bob plugins sync deployed. Verified: 515-test affected set green, 711 card/blocks/snippets tests green, 617 block-id green, npm run validate 14/14 valid, epic-symbols clean. Left uncommitted for the land agent. Two PROPOSED FOLLOW-UP notes recorded (memory recording, docs-check word budgets).

## Dependencies

- **Depends on:** [bob-cli-122.1](bob-cli-122.1.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-122.7](bob-cli-122.7.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-122.9](bob-cli-122.9.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-122.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.4/README.md) | [bob-cli-122.4](bob-cli-122.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@d838d33`](https://github.com/bobs-org/bob-plugins/commit/d838d33879bcd56eb01565e95172c0bc3479bd70) | feat(plugins): thread sase machine through fences, recipes, and pills | [bob-cli-122.4](bob-cli-122.4.md) | 2026-12-21 18:47:46 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-122.11][1] | Check sibling phase notes for rollout state before live drills | 1 |
| read-by | [agent:bob-cli-122.4][2] | Need phase scope, notes, and remaining work | 3 |
| read-by | [agent:bob-cli-122.6][3] | Check whether earlier phases recorded the same test failures | 1 |
| read-by | [agent:bob-cli-122.7][4] | Check sibling phase notes for rollout prerequisites and leftovers | 1 |
| read-by | [agent:bob-cli-122.9][5] | Check follow-ups already recorded by sibling phases | 2 |
| read-by | [agent:research.a5.plan--code][6] | Check whether the d838d338 test failures are already noted | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.11.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.7/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.9/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.a5.plan.md

<!-- sase:referenced-by:end -->
