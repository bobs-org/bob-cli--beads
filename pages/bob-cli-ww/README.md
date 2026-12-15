# Bead: bob-cli-ww — bench\_capture A/B lanes run cold for freshly built binaries because seeded private caches come from the installed bob

[Bead Pages](../README.md) / bob-cli-ww

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-wm.land` · **Size:** small
**Created:** 2026-12-10 16:15:02 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ug][1] | Both undermine bench_capture A/B fidelity for fresh binaries: ug is stale shared build output, this is cold per-build snapshot caches |
| related | [bead:bob-cli-yf][2] | Same A/B fidelity problem from another cause: ww is cold per-build caches, yf is sequential per-binary sampling; both fixes touch the bench_capture main loop |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ug/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-yf/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `scripts/dev/bench_capture seed_private_cache (per-build vault snapshot cache)`

Reported by bob-cli-wm.1 (home-scopes phase of epic bob-cli-wm), PROPOSED FOLLOW-UP note #1. Triaged by the bob-cli-wm land agent.

Root cause. Bob's vault snapshot cache is keyed per binary build. `seed_private_cache` in `scripts/dev/bench_capture` copies the live Bob CLI cache into each lane's private `XDG_CACHE_HOME`. The installed bob wrote that live cache. A freshly built base or changed binary therefore finds no entry for its own build. Both sides of an A/B run cold.

Reproduce (apollo, live vault). Build two release binaries, for example base 7c020306 and 2459b827. Run the `complete-at` lane with private seeded caches. Each `@` keystroke does ~6.6k vault opens at ~550 ms p50. Then run one writable `bob capture-targets -f json` per binary against its private cache, before draft discovery. `@` drops to ~460 opens and ~320 ms p50. The bob-cli-wm.1 and bob-cli-wm.2 commit bodies (2459b827, db436aa3) record both warmed numbers. wm.2's `complete-at` 549.6 ms p50 is the cold figure.

Fix. Warm each binary's private cache with one writable `capture-targets` scan before discovery and measurement. Alternatively, document the step in the script's help and in docs/develop/capture-performance.md. Also consider permanent opt-in `scope-N` route-scope lanes (`@<digit>`, an ambiguous `@<digit><prefix>`, and a unique one). wm.1 and wm.2 used an out-of-tree driver that monkeypatched both.


Every A/B run of bench_capture on freshly built binaries compares two cold caches. Absolute p50s run ~70% above the warm keystroke path, and warm-path regressions hide under cold-start noise. Capture latency gates (decisions:capture-keystrokes-have-latency-budgets) then rely on out-of-tree workarounds.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ww: bench_capture A/B lanes run cold for freshly built binaries because seeded private caches come from the installed bob [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.9.1.land][1] | Candidate duplicate for bench_capture A/B noise follow-up from bob-cli-y6.9.1.1 | 1 |
| read-by | [agent:research.6i.cdx][2] | Compare candidate impact, known evidence, and scope for ranked bug research | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md

<!-- sase:referenced-by:end -->
