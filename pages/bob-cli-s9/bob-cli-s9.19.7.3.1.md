# Bead: bob-cli-s9.19.7.3.1 — Measure the cold-index tail fairly, restore cold-index coalescing, and pass burst acceptance

[Bead Pages](../README.md) / [bob-cli-s9.19.7.3](bob-cli-s9.19.7.3.md) / bob-cli-s9.19.7.3.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.19.7.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.md) · **Assignee:** `bob-cli-s9.19.7.3.1.land`
**Created:** 2026-12-05 12:22:18 EST
**Plan:** [202612/burst\_index\_tail\_acceptance.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/burst_index_tail_acceptance.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/burst_index_tail_acceptance.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/burst_index_tail_acceptance.md

<!-- sase:links:end -->

## Description

bob-ledger-tools's burst coordinator coalesces cold-index work again; a matched 5+5 lane-traced background profile in a window that both builds finish indexing inside passes all four burst_bar targets; bob-cli-s9.19.3.1 and bob-cli-s9.19.3 are closed so the land agent can close bob-cli-s9.19.7.3.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.7.3.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.3.1.land/README.md) | [bob-cli-s9.19.7.3.1](bob-cli-s9.19.7.3.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.7.3.1.2][1] | Check parent epic notes for T2 calibration decision | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.1.2.md

<!-- sase:referenced-by:end -->
