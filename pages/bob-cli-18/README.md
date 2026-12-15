# Bead: bob-cli-18 — Disk-space alerts never leave the box: Alertmanager is inactive with sample receivers

[Bead Pages](../README.md) / bob-cli-18

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15.land/README.md) · **Size:** medium
**Created:** 2026-08-26 10:20:05 EDT · **Closed:** 2026-09-18 12:13:42 EDT

## Description

\## Bug

- **Location:** ``/etc/prometheus/alertmanager.yml` and the `prometheus-alertmanager` service (consumers of `/etc/prometheus/rules/athena-disk-space.rules.yml`)
`

\## Repro

\```bash
systemctl is-active prometheus-alertmanager            # -> inactive
grep -A3 receivers /etc/prometheus/alertmanager.yml    # -> shipped sample receivers
curl -s http://localhost:9090/api/v1/alerts            # -> AthenaHercules* alerts present
\```

`prometheus.yml` already points at `localhost:9093`, and the five `athena.disk-space`
rules added by epic bob-cli-15.7 evaluate correctly (`AthenaHerculesDiskSpaceWarning`
and `AthenaHerculesDiskSpaceCritical` were both pending at 95.24% used when checked on
2026-08-26), but there is no running Alertmanager and no real receiver, so nothing is
delivered.

The box already has a working outbound mail path (Postfix delivers cron output, and
`/etc/anacrontab` sets `MAILTO=bryanbugyi34@gmail.com`), so an email receiver is the
obvious candidate — but picking the notification path is the project owner's call.


\## Impact

Defeats the stated purpose of epic bob-cli-15's guardrails phase: "monitoring alerts
before either filesystem fills again". Today the alerts are only visible to someone who
opens the Prometheus UI. `/mnt/hercules` reaching 100% used — the incident that motivated
the epic — would fire an alert that nobody receives.

Proposed by bob-cli-15.7 as a `PROPOSED FOLLOW-UP:` note; filed by the bob-cli-15 land agent.

## Notes

[2026-10-18T14:24:10Z · bob-cli-8v.land] RESOLUTION EVIDENCE from bob-cli-8v landing: the historically canceled Alertmanager delivery defect is now addressed by bob-cli-8v.1 / bob-cli-8s. Email route is active via local Postfix/Mailjet, including AthenaRootDiskSpaceWarning delivery verified in the phase. Landing 2026-10-18 confirms email notifications_total=5 and all email failure counters=0. Keep the canceled historical resolution; no duplicate or +1 is warranted because the defect is no longer present.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-18: Disk-space alerts never leave the box: Alertmanager is inactive with sample receivers [closed]"]
```
