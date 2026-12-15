# Bead: bob-cli-y6.11.1 — Plugin writers stamp witnessed births and closes

[Bead Pages](../README.md) / [bob-cli-y6.11](bob-cli-y6.11.md) / bob-cli-y6.11.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.11.md) · **Assignee:** `bob-cli-y6.11.1.land`
**Created:** 2026-12-15 00:53:32 EST
**Plan:** [202612/plugin\_instant\_writers.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_instant_writers.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/plugin_instant_writers.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_instant_writers.md

<!-- sase:links:end -->

## Description

Every bob-plugins gesture that births a task or closes one writes the gesture's own minute as `[created_at::]` or `[closed_at::]` beside Tasks' unchanged date, through the bob-ledger-tools `taskInstants` placer, so the date marks show `+ 19:15` / `✓ 19:42` / `⊘ 08:03`; every reopen strips `closed_at`; recurring lines, other-day writes, and reconstructions stay date-only; then deploy with `bob plugins sync`.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.11.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.land/README.md) | [bob-cli-y6.11.1](bob-cli-y6.11.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.11.1.1][1] | Need parent epic context | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.1/README.md

<!-- sase:referenced-by:end -->
