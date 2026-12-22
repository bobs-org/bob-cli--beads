# Bead: bob-cli-122.3 — Make sase-bob work only on its own machine's tasks

[Bead Pages](../README.md) / [bob-cli-122](README.md) / bob-cli-122.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.a1.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.a1.plan.md) · **Assignee:** `bob-cli-122.3` · **Size:** medium
**Created:** 2026-12-21 16:10:18 EST · **Closed:** 2026-12-21 20:26:29 EST
**Plan:** [202612/agent\_machine\_routing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_machine_routing.md)

## Description

bridge: require schema 3, skip other machines' requests at intake, drop requests that move before launch, and refuse unknown machines and %dispatch with a fix.

## Notes

[2026-12-22T01:26:21Z · bob-cli-122.3] PROPOSED FOLLOW-UP: 15 research-mode tests fail on sase 0.19.0 + sase-core-rs 0.46.14 because #research_swarm is unknown_macro (mode stays direct) — identical on clean sase-bob 12cbd17; related bob-cli-11a

[2026-12-22T01:26:29Z · bob-cli-122.3] sase-bob agents-requests schema 3 with machines/machine; intake skips foreign (forgotten only when observed, always-foreign ticks no_op); drop-on-move before launch with moved_reason; claim/scan/status/doctor report machine; %dispatch and old-client payloads refused. just lint green. pytest tests --ignore=e2e: 1718 passed; 15 research-mode failures reproduce on clean 12cbd17. epic-symbols empty. Did not close parent bob-cli-122.

## Dependencies

- **Depends on:** [bob-cli-122.2](bob-cli-122.2.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-122.7](bob-cli-122.7.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-122.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.3/README.md) | [bob-cli-122.3](bob-cli-122.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1pl--code][1] | Second overlap check right before landing bob-cli-123 | 3 |
| read-by | [agent:bob-cli-122.11][2] | Check sibling phase notes for rollout state before live drills | 1 |
| read-by | [agent:bob-cli-122.3][3] | Need the phase scope, notes, and whether remainder work is recorded | 8 |
| read-by | [agent:bob-cli-122.6][4] | Check whether earlier phases recorded the same test failures | 1 |
| read-by | [agent:bob-cli-122.7][5] | Check sibling phase notes for rollout prerequisites and leftovers | 1 |
| read-by | [agent:bob-cli-122.9][6] | Check follow-ups already recorded by sibling phases | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.1pl.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.11.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.6/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.7/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.9/README.md

<!-- sase:referenced-by:end -->
