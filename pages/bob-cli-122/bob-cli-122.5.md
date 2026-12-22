# Bead: bob-cli-122.5 — Accept a machine in the capture recipe marker

[Bead Pages](../README.md) / [bob-cli-122](README.md) / bob-cli-122.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.a1.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.a1.plan.md) · **Assignee:** `bob-cli-122.5` · **Size:** medium
**Created:** 2026-12-21 16:10:18 EST · **Closed:** 2026-12-21 18:36:36 EST
**Plan:** [202612/agent\_machine\_routing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_machine_routing.md)

## Description

grammar: read %sase:<machine> as grammar 54 on new and existing tasks, with re-addressing, teaching refusals, a sase_machine span, and dry-run facts.

## Notes

[2026-12-21T22:58:58Z · bob-cli-122.5] PROPOSED FOLLOW-UP: Restore docs-check after its baseline budget lint: docs/develop/plugins/plugin-apis.md is 10,737/8,000 words, docs/reference/mac-capture/capture-panel.md is 6,022/6,000, and docs/reference/plugins/bob-navigation-hotkeys.md is 6,026/6,000; none is changed in this phase.

[2026-12-21T23:36:36Z · bob-cli-122.5] Implemented grammar 54 machine routing, machine spans and dry-run facts. Verified cargo check --lib, SASE block tests (39), full CLI tests (5332), docs-gen, and formatting. docs-check still fails on the three unchanged over-budget pages; recorded the follow-up. Final docs build retry could not refresh the cached bob-plugins clone.

## Dependencies

- **Depends on:** [bob-cli-122.1](bob-cli-122.1.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-122.6](bob-cli-122.6.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-122.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.5/README.md) | [bob-cli-122.5](bob-cli-122.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ebf4c6e`](https://github.com/bobs-org/bob-cli/commit/ebf4c6ef6975070d640c4f3590bfd46a8cbe32df) | feat(capture)!: route SASE recipes to configured machines | [bob-cli-122.5](bob-cli-122.5.md) | 2026-12-21 20:00:51 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-122.11][1] | Check sibling phase notes for rollout state before live drills | 1 |
| read-by | [agent:bob-cli-122.5][2] | Need the phase scope, notes, and design file before continuing prior work | 1 |
| read-by | [agent:bob-cli-122.6][3] | Prior phase notes for completion phase | 3 |
| read-by | [agent:bob-cli-122.7][4] | Check sibling phase notes for rollout prerequisites and leftovers | 1 |
| read-by | [agent:bob-cli-122.9][5] | Check follow-ups already recorded by sibling phases | 1 |
| read-by | [agent:bob-cli-129.1.1][6] | Check whether the docs-check baseline failure is already tracked | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.11.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.7/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.9/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-129.1.1/README.md

<!-- sase:referenced-by:end -->
