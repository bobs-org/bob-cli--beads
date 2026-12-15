# Bead: bob-cli-nx — dependency-link-consumption cross-file setLocal 1000 ms waitUntil flakes under full npm test load

[Bead Pages](../README.md) / bob-cli-nx

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-nh.7.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-nh.7.1.land.md) · **Size:** small
**Created:** 2026-11-20 08:56:26 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-m1][1] | Another dependency-area node that flakes under full npm test load |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-m1/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `scripts/test-navigation-dependency-link-consumption.cjs::setLocalTaskDependencyLink_cross-file_continuation_removes_the_live_link`
- **Repro:** `npm test; node --test scripts/test-navigation-dependency-link-consumption.cjs`

Observed during the bob-cli-nh.7.1 intention-card landing on bob-plugins b1a655a plus uncommitted intention-card changes (none touch dependency links or navigation-hotkeys). Full `npm test` (default parallel node --test, ~2150% CPU) failed this node once in two full runs: waitUntil at scripts/test-navigation-dependency-link-consumption.cjs:53 (called from :498) hit its default 1000 ms Date.now() timeout with "cross-file setLocal did not consume the live link" (test duration 1688 ms). The second full run passed it, and the file passed 19/19 in isolation on both the clean base and the changed tree. Root cause looks like a fixed 1000 ms polling bound on asynchronous cross-file consumption that parallel suite load exceeds, not a functional regression. Fail rate: 1 of 2 full parallel runs, 0 of 2 serial file runs. Make the wait load-tolerant (await the writer's own completion or a deterministic signal) without weakening the consumption assertion (compare bob-cli-m1 for another load-sensitive dependency node).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-nx: dependency-link-consumption cross-file setLocal 1000 ms waitUntil flakes under full npm test load [ready]"]
```
