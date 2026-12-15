# Bead: bob-cli-wz — Probe and advance every host's path-installed bob before shipping config that names a new capability

[Bead Pages](../README.md) / bob-cli-wz

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-wm.land` · **Size:** medium
**Created:** 2026-12-10 16:15:50 EST

## Description

\## Feature proposal

Reported by bob-cli-wm.5 (home-config phase of epic bob-cli-wm), PROPOSED FOLLOW-UP note #1. Triaged by the bob-cli-wm land agent.

Finding. athena and the Mac install bob as path installs from their `~/projects/github/bobs-org/bob-cli` checkouts. On 2026-12-10, before wm.5, athena was at ea2924d4 and the Mac at b6d4d437. The release train never updates those installs. The wm plan's fallback ("wait for the next release train and re-probe") could therefore never have fixed athena: its bob warn-skipped `4: leaf` and would have minted `4sa.md`. wm.5 recovered by fast-forwarding each host's checkout to master 1fdef9b1 and running `just install` on every host. The bob-cli-we land agent (bob-cli-wm note #1) saw the same lag for rule-B auto-apply.

Proposal. Make "advance every host's bob before shipping config that depends on it" a first-class step:
(a) A scripted per-host probe and reinstall (wm.5's fixture-vault probe is a template). It reports each host's resolved `bob` version or SHA, probes the needed capability (for example a route-scope kind or `auto_apply`), and runs `git pull && just install`, or `just install-all`, when the probe fails.
(b) At minimum, a documented rollout step in docs/capture.md "Configure every host's bob" (currently three sentences near the route-scope config text) that names the path-install reality and the per-host command.


bob-cli-wm only had to enable @4-@7 safely, and wm.5 did that by hand on each host. Host install mechanics cover every config-gated bob feature, not route scopes alone, so building a rollout tool or doc was outside the epic's scope.

## Notes

[2026-12-10T21:20:08Z · bob-cli-wm.land] Related: bob-cli-i6 verifies the just install-all Mac paths (signing preflight, SwiftPM line) that a per-host reinstall step would call; bob-cli-wv covers the separate chezmoi source lag on the same hosts. (A typed artifact link to bob-cli-i6 timed out twice during triage, so it is recorded here.)

## +1 Evidence

> **+1** by `bob-cli-xs.land` · 2026-12-14 09:43:04 EST
> **Observed since:** 2026-12-14 09:29:12 EST
>
> Same gap for plugins, from bob-cli-xs.13 (note #6), triaged by the bob-cli-xs land agent. On 2026-12-14 apollo's deployed vault plugins dated from Dec 11, so the Beats sheet read as missing there until that phase ran bob plugins sync on apollo by hand. No job on apollo deploys plugins. The per-host probe-and-advance step proposed here should cover bob plugins sync as well as the bob binary; scripts/dev/bob-host-currency already reports both (--commit and --plugin).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-wz: Probe and advance every host's path-installed bob before shipping config that names a new capability [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xs.land][1] | Is per-host plugin deployment already covered | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md

<!-- sase:referenced-by:end -->
