# Bead: bob-cli-13p.10 — Tell the agent about TODOs that were left in

[Bead Pages](../README.md) / [bob-cli-13p](README.md) / bob-cli-13p.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.kg--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.kg.md) · **Assignee:** `bob-cli-13p.10` · **Size:** small
**Created:** 2026-12-22 16:25:57 EST · **Closed:** 2026-12-22 19:09:56 EST
**Plan:** [202612/task\_todos\_2.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_todos_2.md)

## Description

bridge: add the count and a request to address open TODOs to dispatched worker instructions and bound macro prompts.

## Notes

[2026-12-23T00:09:32Z · bob-cli-13p.10] PROPOSED FOLLOW-UP: Raise the scope of bob-cli-11a — the missing research_swarm provider (sase-research-artifacts) now breaks 59 sase-bob nodes on clean e164684, locally and in main CI run 51192383040: the 15 it already lists plus 44 test_planning_swarm_* setup errors in tests/test_harvest.py that e164684 added. It also drops coverage below the 90% floor. Installing the plugin in the same source-backed venv makes all 59 pass.

[2026-12-23T00:09:41Z · bob-cli-13p.10] PROPOSED FOLLOW-UP: Tell /bob_claim agents about open TODOs — `sase bob claim` prints delivery_instructions without the TODO line (claim.py::_delivery_instructions). Those agents see the count only if they read the bead description. The phase scope named only _bead_draft and render_prompt_part, so it was left alone.

[2026-12-23T00:09:56Z · bob-cli-13p.10] sase-bob now reads todo_count (missing or malformed reads as 0) and adds one TODO line before the return contract in worker bead descriptions (section and legacy, first draft and redo) and in bound #bob prompts. Unbound prompts are unchanged. Tests cover zero, one, several, malformed and missing counts, and prove that marker and recipe macro syntax stays quoted. ruff and mypy pass. sase tool run check exits 1 with 32 failures and 44 errors, the same set as clean e164684: with sase-research-artifacts installed the 59 swarm tests pass (bob-cli-11a), with a clean HOME the 6 macro workflow tests pass (bob-cli-132), and the other 8 tests are the stale assertions in bob-cli-126.

## Dependencies

- **Depends on:** [bob-cli-13p.1](bob-cli-13p.1.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13p.11](bob-cli-13p.11.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13p.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.10/README.md) | [bob-cli-13p.10](bob-cli-13p.10.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13p.10][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-13p.11][2] | Need sibling phase notes for acceptance | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.10/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.11/README.md

<!-- sase:referenced-by:end -->
