# Bead: bob-cli-tq — Collect the deferred Mac capture in-app signpost acceptance

[Bead Pages](../README.md) / bob-cli-tq

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t1.15.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.15.land.md) · **Size:** small
**Created:** 2026-12-03 09:02:53 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-wr][1] | Owner-assisted in-app Scripts/capture-perf-report session; the scoped-route lanes can share that session |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wr/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-t1.15.3 note #2. The repair plan explicitly permits bench-only Mac acceptance when the owner cannot perform an in-app session, with this work tracked separately. The Mac subprocess benchmark exists (file:explicit:6091c23139c9cd56cba49a34), but no post-change in-app capture-perf-report was collected. docs/develop/capture-performance.md still labels panel-order, keystroke-to-paint/local filter, and process-count evidence as owed.

Use /sase_repo for bob-mac-capture and /sase_questions to arrange Bryan's session. Identify the then-current tested app SHA (22e0d5e2 was the repair baseline; CI snapshot c7c1531a, run 47109572222, has an identical tree). Ask Bryan to install that exact build and type the scripted #, =, +, &, ~, link-preview, commit-then-type, and hotkey-show cases. Collect Scripts/capture-perf-report within its unified-log window, attach the JSON to this task, and record first-use, warm, and invalidated spans and per-lane process counts alongside the frozen budgets in the runbook. Use the actual current Go To grammar. Distinguish bob subprocess timing from app paint; report misses without redefining budgets. No app/source repair or new instrumentation is presumed. Small because the report tool and scripted acceptance procedure already exist; this is one owner-assisted measurement and documentation update.

---

\## Feature proposal

Run the existing owner-assisted capture-perf-report session and publish the app paint/filter/process-count evidence.

The approved repair plan explicitly permits deferral of this owner-assisted session after Mac bench acceptance; no new code is required.

## References

- file:explicit:6091c23139c9cd56cba49a34

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tq: Collect the deferred Mac capture in-app signpost acceptance [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-we.land][1] | Candidate duplicate for Mac-measured scoped route latency follow-up | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-we.land/README.md

<!-- sase:referenced-by:end -->
