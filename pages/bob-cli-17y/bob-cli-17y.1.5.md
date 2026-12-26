# Bead: bob-cli-17y.1.5 — Agents on the card and in the stage

[Bead Pages](../README.md) / [bob-cli-17y.1](bob-cli-17y.1.md) / bob-cli-17y.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-17y--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-17y.md) · **Assignee:** `bob-cli-17y.1.5` · **Size:** medium
**Created:** 2026-12-26 13:23:45 EST · **Closed:** 2026-12-26 16:04:53 EST
**Plan:** [202612/task\_card\_agent\_stage.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_card_agent_stage.md)

## Description

runs: show agent state on the card's first screen, add the run face with epic and swarm progress and several agents, and guard Run again using the linked notes and preview.

## Notes

[2026-12-26T21:04:41Z · bob-cli-17y.1.5] For phase linked (17y.1.6): the run reader is readTaskCardAgentRuns(target) in 355c, over the pure model 319j. taskCardAgentAvailability(session, readRuns) in 319 returns `runs`, and turns a single Task Link away with "Open the card on the task itself to use Agent": that is the text and branch to replace. The stage has two faces (stage.face run|compose), chosen by taskCardAgentFaceFor; refreshTaskCardAgentNote switches between them.

[2026-12-26T21:04:47Z · bob-cli-17y.1.5] For phase finish (17y.1.7 or later): docs/task-card.md is at its 6000-word lint limit, so the run face has its own page, docs/task-card-agent-runs.md, in nav.yml. agent-chips.md is at the limit too and has no link to it yet. scripts/obsidian-task-card-agent-e2e.cjs now has a `runs` group (4 cases with the real Agent Card); extend that. docs:check still stops at the stale bob-cli docs/develop/decisions.md, already recorded on .1 to .4.

[2026-12-26T21:04:53Z · bob-cli-17y.1.5] The Agent row and stage now show the agents a task has: state, epic and swarm progress, several agents, Armed again and refusals, closed tasks, and a guarded Run again. bob-navigation-hotkeys 2.141.0. Verified: test:unit 860 files 0 fail, test:perf 74/74, live Obsidian Agent e2e 19/19 (new runs group 4/4), build:check, validate, inventory check, gallery of 196 images with no overflow (sampled by eye). Synced to the vault without -F, files match. docs:check passes lint and stops only at the already recorded stale bob-cli decisions.md.

## Dependencies

- **Depends on:** [bob-cli-17y.1.1](bob-cli-17y.1.1.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [bob-cli-17y.1.4](bob-cli-17y.1.4.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [bob-cli-17y.1.6](bob-cli-17y.1.6.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-17y.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.5/README.md) | [bob-cli-17y.1.5](bob-cli-17y.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@d0d7759`](https://github.com/bobs-org/bob-plugins/commit/d0d7759e9f297cdbed2d7315980db4279d975531) | feat(bob-navigation-hotkeys): show a task's agents on the Task Card | [bob-cli-17y.1.5](bob-cli-17y.1.5.md) | 2026-12-26 16:05:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-17y.1.5][1] | Check for changes before closing the phase | 2 |
| read-by | [agent:bob-cli-17y.1.6][2] | Sibling phase notes for the linked phase | 1 |
| read-by | [agent:bob-cli-17y.1.7][3] | Sibling phase notes for docs and proof phase | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.6/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.7/README.md

<!-- sase:referenced-by:end -->
