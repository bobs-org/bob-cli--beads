# Bead: bob-cli-p2 — bob-ledger-tools re-runs failing bob list/report commands on every workspace event with no failure cache or backoff

[Bead Pages](../README.md) / bob-cli-p2

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-o6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-o6.land/README.md) · **Size:** medium
**Created:** 2026-11-21 19:21:50 EST

## Description

Proposed by bob-cli-o6.1 (note #3, PROPOSED FOLLOW-UP) and triaged by the bob-cli-o6 land agent. In the title-slot spike (5-note scratch vault, bob refused by a shim, 102 s of file switches and mode changes) bob-ledger-tools made 755 child invocations, about 7.4/s: gmail list 150, albums list 99, notebooks list 97, projects list 97, areas list 85, and bank report, config, and subscriptions 74 each. Failures are retried on ordinary workspace events with no caching or backoff. Consider caching failures or backing off while bob is missing or failing.

---

\## Bug

- **Location:** `plugins/bob-ledger-tools workspace-event refresh lanes (bob list/report invocations)`

Run the o6.1 title-slot spike setup: isolated vault with a bob shim that exits nonzero, then switch files and modes for ~100 s and count invocations in the shim log (755 observed)

Any host where bob is missing, mid-upgrade, or failing pays ~7/s of doomed subprocess spawns during ordinary editing, adding load exactly when the host is already unhealthy

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-p2: bob-ledger-tools re-runs failing bob list/report commands on every workspace event with no failure cache or backoff [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-qq.10.land][1] | Candidate related report for catalog revalidation spawns on workspace events | 1 |
| read-by | [agent:research.6i.cdx][2] | Check additional broad-impact candidates before final ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-qq.10.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md

<!-- sase:referenced-by:end -->
