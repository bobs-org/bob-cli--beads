# Bead: bob-cli-15g.1 — Launch SASE agents from Google Keep notes

[Bead Pages](../README.md) / [bob-cli-15g](README.md) / bob-cli-15g.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15g.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15g.plan.md) · **Assignee:** `bob-cli-15g.1.land`
**Created:** 2026-12-23 21:07:30 EST
**Plan:** [202612/keep\_notes\_launch\_agents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/keep_notes_launch_agents.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/keep_notes_launch_agents.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/keep_notes_launch_agents.md

<!-- sase:links:end -->

## Description

A Google Keep note tagged `#sase #+project` becomes one Bob task that launches one agent, the note's title shows what happened and when, and `bob gkeep pull` clears it without importing it again. `#+project` alone files a note in the right place.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15g.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.land/README.md) | [bob-cli-15g.1](bob-cli-15g.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15g.1.3][1] | Need sibling phase state and notes | 1 |
| read-by | [agent:bob-cli-15g.1.5][2] | Epic notes | 1 |
| read-by | [agent:bob-cli-15g.1.7][3] | Need epic notes and phase statuses | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.7/README.md

<!-- sase:referenced-by:end -->
