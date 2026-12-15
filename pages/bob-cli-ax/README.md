# Bead: bob-cli-ax — Athena Prometheus clipster\_server scrape job (127.0.0.1:9102) is permanently down

[Bead Pages](../README.md) / bob-cli-ax

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.land.md) · **Size:** small
**Created:** 2026-10-23 12:27:26 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-97][1] | bob-cli-97's endpoint matrix found clipster_server permanently down; its prometheus.yml source now lives in tailnet hosts/athena/monitoring |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-97/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `athena:/etc/prometheus/prometheus.yml job clipster_server (source: tailnet hosts/athena/monitoring/prometheus.yml)`

On athena, 2026-10-23:

\```bash
curl -s http://127.0.0.1:9090/api/v1/targets | python3 -c 'import json,sys; [print(t["labels"]["job"], t["health"]) for t in json.load(sys.stdin)["data"]["activeTargets"]]'
\# clipster_server down; node/prometheus/pushgateway/rfserver up
ss -ltn | grep ':9102'          # nothing listens
command -v clipster             # not installed
\```

The `clipster_server` scrape job (127.0.0.1:9102) in `/etc/prometheus/prometheus.yml` can never succeed. The clipster binary is not installed, athena has no X session, and Bryan's user supervisord `[program:clipster]` runs `wait_for_xserver && clipster ...`, which can never start. The job's source copy is now tailnet `hosts/athena/monitoring/prometheus.yml`.

Fix: remove the `clipster_server` job (and the dead `[program:clipster]` entry, if Bryan confirms clipster is retired on athena) from the source. Run `promtool check config`, install through a reviewed `/sase_sudo` gate using the README's install steps, and confirm every remaining target is `up`. Keep 9102 in the nftables drop set or remove it deliberately. Proposed by bob-cli-an.3 (PROPOSED FOLLOW-UP #2). Size small: the root cause is known and the change is one config job.


A permanently down target means "all targets up" can't serve as a health invariant: every verification run has to explain it away, and any future `up == 0` alert would fire forever.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ax: Athena Prometheus clipster_server scrape job (127.0.0.1:9102) is permanently down [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.3b.cld][2] | Ranking open task beads; list JSON omitted these descriptions | 1 |
| read-by | [agent:research.3b.grk][3] | Rank high-impact ready task beads and check overlap with live epics | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.grk/README.md

<!-- sase:referenced-by:end -->
