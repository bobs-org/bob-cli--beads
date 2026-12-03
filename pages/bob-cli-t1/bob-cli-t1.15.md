# Bead: bob-cli-t1.15 — Finish the capture-latency epic — repair its regressions and take the Mac acceptance

[Bead Pages](../README.md) / [bob-cli-t1](README.md) / bob-cli-t1.15

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.land.md) · **Assignee:** `bob-cli-t1.15.land`
**Created:** 2026-12-03 03:54:30 EST
**Plan:** [202612/capture\_latency\_land\_repairs.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_latency_land_repairs.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_latency_land_repairs.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_latency_land_repairs.md

<!-- sase:links:end -->

## Description

Every regression the capture-latency epic (bob-cli-t1) introduced is fixed. bob-cli's clippy gate and lib tests no longer fail on t1 code, and the request caches stop leaking outside a capture batch. bob-mac-capture master builds and passes CI with the snapshot-store tests t1.13 owed, and a cancelled parse can no longer wedge its lane. The Mac p95 acceptance that t1.14 skipped is measured and recorded.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.15.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.15.land/README.md) | [bob-cli-t1.15](bob-cli-t1.15.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t1.15.1][1] | Need parent epic DECISIONS, plan, and remaining work context | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.15.1/README.md

<!-- sase:referenced-by:end -->
