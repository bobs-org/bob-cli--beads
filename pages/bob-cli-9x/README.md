# Bead: bob-cli-9x — Alert across hosts when vault-sync halts

[Bead Pages](../README.md) / bob-cli-9x

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.122](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.122.md) · **Size:** large
**Created:** 2026-10-19 13:01:54 EDT

## Description

Add cross-host alerting for a newly halted bob vault-sync cycle, including headless athena and apollo. The current incident plan removes the broken bob notify calls because they cannot reach anyone on those servers; this feature needs its own delivery and deduplication design.

---

\## Feature proposal

Provide a reliable cross-host alert when bob vault-sync enters its repeated-merge halt state, including on headless athena and apollo.

The approved tale fixes sync recovery and removes a dead local notification call. Choosing and implementing a cross-host delivery channel is a separate capability with transport and recipient decisions.

## Notes

[2026-11-06T00:52:34Z · bob-cli-h8.land] Delivery-route suggestion from bob-cli-h8.7 note #10 (triaged by bob-cli-h8 land agent): athena now has a proven single alert path, Prometheus rules -> Alertmanager 127.0.0.1:9093 -> Postfix/Mailjet -> Gmail. The hostile-alert work (tailnet 2e0ecaa + 0e500d5) verified FIRING and RESOLVED mail end to end on 2026-11-05 (Bryan confirmed receipt). Pair the vault-sync halt alerts onto that route instead of adding a second delivery stack. Model the rules on athena/etc/prometheus/rules/athena-hostile.rules.yml and its promtool tests.

## +1 Evidence

> **+1** by `122--2` · 2026-10-19 13:27:49 EDT
> **Observed since:** 2026-10-19 13:16:53 EDT
>
> Corroboration from vault-sync conflict-loop implementation (plan:202610/vault_sync_conflict_loop_fix.md): just check now passes with halt breaker (halted_merge_head/aborted_merge_head) and removed dead bob notify calls; headless athena/apollo still have no delivery channel for a new halt, so cross-host alerting remains a separate capability.

## References

- [plan:202610/vault\_sync\_conflict\_loop\_fix.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/vault_sync_conflict_loop_fix.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-9x: Alert across hosts when vault-sync halts [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:122--2][1] | Need the candidate halt-alert report before corroborating | 1 |
| read-by | [agent:1bf][2] | Ranking the most impactful open task beads for an impact-ranking research report | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.land][3] | Batch-12 candidate ranking (security/content-loss tier) | 1 |
| read-by | [agent:bob-cli-an.6.land][4] | Lander bob-cli-an.6 obsolescence sweep | 2 |
| read-by | [agent:bob-cli-h8.land][5] | Candidate duplicates for Chromium timeout and wikilink budget flakes | 2 |
| read-by | [agent:research.3b.cdx][6] | Check the most recent corroborated halt evidence and dependency state | 3 |
| read-by | [agent:research.3b.final][7] | Check scope, repo location and conflict surface of contested candidates for the consolidated ranking | 1 |
| read-by | [agent:research.3b.grk][8] | Rank high-impact ready task beads and check overlap with live epics | 1 |
| read-by | [agent:research.3b.mus][9] | research top beads needs mac build, ledger, and alert bead details | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.122.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.1bf/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.final/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.grk/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.mus/README.md

<!-- sase:referenced-by:end -->
