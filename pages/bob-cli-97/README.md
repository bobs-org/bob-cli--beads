# Bead: bob-cli-97 — Restrict Athena Prometheus, pushgateway, and node-exporter listeners to intended clients

[Bead Pages](../README.md) / bob-cli-97

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-8v.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-8v.land.md) · **Size:** large
**Created:** 2026-10-18 10:22:54 EDT · **Closed:** 2026-10-23 12:31:25 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-8r][1] | Restrict monitoring listeners without disrupting future detection rules or the existing email route |
| related | [bead:bob-cli-8u][2] | Adjacent pre-existing network exposures on Athena, with separate services and fixes |
| related | [bead:bob-cli-aw][3] | bob-cli-97 restricted rfserver's metrics port 9101 and the monitoring listeners; the function port 23401 was intentionally left for this task |
| related | [bead:bob-cli-ax][4] | bob-cli-97's endpoint matrix found clipster_server permanently down; its prometheus.yml source now lives in tailnet hosts/athena/monitoring |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8r/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8u/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-aw/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ax/README.md

<!-- sase:links:end -->

## Description

Inventory legitimate Prometheus scrapes, push clients, dashboards and existing firewall policy. Choose loopback/tailnet-bound listeners or an equivalent restricted access path that preserves required clients; apply through reviewed sase_sudo and verify both allowed access and denied unintended access. Do not blindly bind every service to loopback before checking remote clients. Keep the bob-cli-8v email route and apt-health scrape working. Distinct from bob-cli-8r detection rules and bob-cli-8u supervisor RPC exposure. Size large because the intended access boundary and remote consumers require planning.

---

\## Bug

- **Location:** `athena: Prometheus :9090, pushgateway :9091, node exporter :9100`

On athena at 2026-10-18 landing, ss -ltn shows LISTEN *:9090, *:9091 and *:9100, while Alertmanager is 127.0.0.1:9093. This confirms wildcard binds, not public-internet reachability; firewall and network routes still need inspection.

Monitoring data and the pushgateway ingestion surface are exposed to every network interface allowed by the host firewall, beyond a deliberately chosen monitoring audience.

## Notes

[2026-10-23T16:00:14Z · bob-cli-an.3--1] Verification 2026-10-23 (phase bob-cli-an.3, sudo gate approve): daemon-reload exit 0, NeedDaemonReload=no with prometheus/pushgateway/node-exporter/alertmanager all active/running. ss -ltn: 127.0.0.1:9090, 127.0.0.1:9091, 127.0.0.1:9100, 127.0.0.1:9101 (rfserver pid 3181265), 127.0.0.1:9093; no IPv6 wildcards on those ports; :23401 still 0.0.0.0 intentionally (token-authed, see follow-up). nft athena_monitoring: iifname lo tcp dport {9090,9091,9100,9101,9102} accept else drop; iptables INPUT/FORWARD consistent. Probes: curl 200 on 127.0.0.1:9090/-/healthy, 9091/-/healthy, 9100/metrics, 9093/-/healthy, 9101/metrics; refused (000) on 100.87.31.114 and 192.168.1.156 for all five. /api/v1/targets: node/prometheus/pushgateway/rfserver UP, clipster_server DOWN (known stale :9102 no listener). athena_apt_health_last_run_timestamp_seconds present. No test emails sent. Fix retained: server.py pc.start_http_server(9101, addr=127.0.0.1), drop-ins bind 9090/9091/9100 to 127.0.0.1.

[2026-10-23T16:31:25Z · bob-cli-an.land] Lander bob-cli-an.land verified on athena 2026-10-23. ss shows 9090, 9091, 9100, 9101, and 9093 bound to 127.0.0.1 only. Loopback probes return 200 on all five. Remote TCP probes from apollo to athena's tailnet IP on 9090 and 9100, and HTTP probes on 9090, 9091, 9100, 9101, and 9093, all fail. Prometheus targets node, prometheus, pushgateway, and rfserver are up, and athena_apt_health is present. Alertmanager config and email route are untouched, and no test emails were sent. The enabled athena-monitoring-boundary.service loads nft table inet athena_monitoring, which accepts on lo and drops elsewhere, for IPv4 and IPv6. Phase bob-cli-an.3 left its install source uncommitted; the lander recovered it from the workspace-11 SASE rescue patch, confirmed all seven files byte-identical to the installed copies, and staged it with README, install, verify, and rollback steps in tailnet hosts/athena/monitoring. Follow-ups: rfserver function port 0.0.0.0:23401 is bob-cli-aw, the dead clipster_server scrape is bob-cli-ax, and the user multivisor 8052/8100 listeners are bob-cli-av.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-97: Restrict Athena Prometheus, pushgateway, and node-exporter listeners to intended clients [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-8v.land--1][1] | Closeout recheck of status and notes | 1 |
| read-by | [agent:bob-cli-an.4][2] | Check task close status for prior phases | 1 |
| read-by | [agent:bob-cli-an.land][3] | Lander: verify epic-owned task status and evidence | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-8v.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.land.md

<!-- sase:referenced-by:end -->
