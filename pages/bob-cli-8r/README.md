# Bead: bob-cli-8r — Alert on hostile CPU, /tmp execution, and mining-pool egress on athena

[Bead Pages](../README.md) / bob-cli-8r

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.8f.f0` · **Size:** large
**Created:** 2026-10-17 10:05:09 EDT · **Closed:** 2026-11-05 19:54:54 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-97][1] | Restrict monitoring listeners without disrupting future detection rules or the existing email route |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-97/README.md

<!-- sase:links:end -->

## Description

Add Prometheus alerts on athena that would have caught the 2026-10-17 Plex compromise within minutes instead of ~5 hours:

- sustained CPU (>2 cores for 10m) by service accounts (`plex`, `debian-transmission`, `prometheus`, ...) — needs a per-user/process metric source (process-exporter or a node_exporter textfile collector), since node_exporter alone only shows host load (load average sat near 70 from ~02:15 to ~07:00 unnoticed);
- any process executing from `/tmp`, `/var/tmp`, `/dev/shm`, or a deleted binary;
- outbound TCP to common mining-pool ports (3333/4444/5555/14444) — e.g. an nft counter exported via textfile;
- route alerts to a channel Bryan actually sees (Telegram/email).

Evidence: research:202610/athena_plex_compromise_incident_report.md ("Preventing a repeat" #6).

---

\## Feature proposal

Prometheus alerts for service-account CPU, exec from writable dirs, and mining-pool egress on athena

Incident response for the athena Plex compromise contains and patches the host; monitoring changes are separate infrastructure work the approved plan defers to follow-ups.

## Notes

[2026-10-18T14:24:06Z · bob-cli-8v.land] INTEGRATION from bob-cli-8v landing, proposed by bob-cli-8v.1 note #5: athena.apt rules and email delivery are now live. Reuse the existing Alertmanager 127.0.0.1:9093 -> localhost Postfix/Mailjet -> bryanbugyi34@gmail.com route, send_resolved=true, grouping by alertname, 24h repeats; do not install a second delivery stack. Phase evidence verified FIRING pipeline/stale/disk alerts and RESOLVED stale in Gmail on 2026-10-17. Landing on 2026-10-18 independently checked all seven athena.apt rules health=ok and Alertmanager email notifications_total=5 with all email failed counters=0. Tailnet 1657987 plus 60d34ae/95c8a50 contains source/runbook. Listener exposure is a separate follow-up bob-cli-97.

[2026-11-06T00:54:54Z · bob-cli-h8.land] Done by bob-cli-h8.7, verified by the h8 land agent. tailnet origin/main holds 2e0ecaa (hostile CPU/exec/mining-egress alerts) and 0e500d5 (repair and alert-delivery verification). Approved sudo gate sudo-a23b6ebe ran all 24 commands. /var/lib/athena-hostile-proof/latest.json reports passed: synthetic /tmp sleep and 192.0.2.1:3333 egress fired and resolved. Bryan confirmed Gmail received FIRING and RESOLVED for AthenaHostileWritableDirExec and AthenaHostileMiningEgress (question gate b428d9aa). verify-stack passed: process-exporter only on 127.0.0.1:9256, 17 per-user CPU groups, nft_ok=1, 7 rules healthy.

## References

- research:202610/athena\_plex\_compromise\_incident\_report.md

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-8r: Alert on hostile CPU, /tmp execution, and mining-pool egress on athena [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.land][1] | Batch-12 candidate ranking (security/content-loss tier) | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-h8.7--1][3] | Need 8r scope before closing | 1 |
| read-by | [agent:bob-cli-h8.land][4] | Check status of task beads the epic was meant to close | 2 |
| read-by | [agent:research.3b.cdx][5] | Evaluate data loss, reliability, and workflow impact across competing task candidates | 2 |
| read-by | [agent:research.3b.final][6] | Check scope, repo location and conflict surface of contested candidates for the consolidated ranking | 1 |
| read-by | [agent:research.3b.grk][7] | Rank high-impact ready task beads and check overlap with live epics | 1 |
| read-by | [agent:research.3b.mus][8] | research top beads needs bead detail for ranking | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-h8.7.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.final/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.grk/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.mus/README.md

<!-- sase:referenced-by:end -->
