# Bead: bob-cli-18w.1 — Name any row under a task, and keep that name when it becomes a task and back

[Bead Pages](../README.md) / [bob-cli-18w](README.md) / bob-cli-18w.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-18w.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-18w.plan.md) · **Assignee:** `bob-cli-18w.1.land`
**Created:** 2026-12-27 13:49:15 EST
**Plan:** [202612/nested\_block\_ids.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/nested_block_ids.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/nested_block_ids.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/nested_block_ids.md

<!-- sase:links:end -->

## Description

A requirement or nested note can carry an ordinary ^id that capture, promote, demote, recurrence, and moves all keep intact, so a link such as [[db#^empty-input]] keeps opening the same work while it changes from requirement to task and back.

## Notes

[2026-12-28T02:17:36Z · sase-25r.1.land] DISCOVERED ISSUE: bob-cli CI is red on every commit since 97863cafc (bob-cli-18w.1.6). The package job fails with: test-only file included; exclude it in Cargo.toml: src/native/task_demote/round_trip.rs. Still red on f46f69ceb. Fix: add that file to the exclude list in Cargo.toml, then run just package-check. Found by the sase-25r.1 land agent.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-18w.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.land/README.md) | [bob-cli-18w.1](bob-cli-18w.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-18w.1.10][1] | See epic phases, order and notes | 1 |
| read-by | [agent:bob-cli-18w.1.3][2] | Epic notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.10/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.3/README.md

<!-- sase:referenced-by:end -->
