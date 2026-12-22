# Bead: bob-cli-122.1 — Read and write a machine on the recipe fence

[Bead Pages](../README.md) / [bob-cli-122](README.md) / bob-cli-122.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.a1.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.a1.plan.md) · **Assignee:** `bob-cli-122.1` · **Size:** medium
**Created:** 2026-12-21 16:10:17 EST · **Closed:** 2026-12-21 17:21:00 EST
**Plan:** [202612/agent\_machine\_routing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_machine_routing.md)

## Description

envelope: add the agents.machines config, one shared parser for the sase fence opener, and machine-preserving writes in every bob-cli path that touches a recipe.

## Notes

[2026-12-21T22:21:00Z · bob-cli-122.1] Envelope: agents.machines (Invalid never breaks list/show/bind; dispatch config_invalid), shared parse_sase_opener (sase @machine), machine-preserving writers/tidy/merge, schema-2 named_sase_machine overlay. just check passed (fmt, clippy -D unused, workspace tests). TA31–TA33, RL87–RL88, RW109–RW110.

## Dependencies

- **Blocks:** [bob-cli-122.2](bob-cli-122.2.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-122.4](bob-cli-122.4.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-122.5](bob-cli-122.5.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-122.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.1/README.md) | [bob-cli-122.1](bob-cli-122.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f32d54b`](https://github.com/bobs-org/bob-cli/commit/f32d54b74c8842dbf7ee6ef928a7f78f5660d796) | feat(agents): parse and write named machines on SASE fences | [bob-cli-122.1](bob-cli-122.1.md) | 2026-12-21 17:22:37 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-122.1][1] | Need full notes, design file path, and remaining work from prior agents | 3 |
| read-by | [agent:bob-cli-122.11][2] | Check sibling phase notes for rollout state before live drills | 1 |
| read-by | [agent:bob-cli-122.6][3] | Check whether earlier phases recorded the same test failures | 1 |
| read-by | [agent:bob-cli-122.7][4] | Check sibling phase notes for rollout prerequisites and leftovers | 1 |
| read-by | [agent:bob-cli-122.9][5] | Check follow-ups already recorded by sibling phases | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.11.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.7/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.9/README.md

<!-- sase:referenced-by:end -->
