# Bead: bob-cli-yf — bench\_capture A/B runs each binary's samples in one sequential block, so 5-run comparisons report phantom regressions

[Bead Pages](../README.md) / bob-cli-yf

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.9.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.land/README.md) · **Size:** small
**Created:** 2026-12-15 04:48:44 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ug][1] | Stale shared release binaries also skew bench_capture A/B numbers |
| related | [bead:bob-cli-ww][2] | Same A/B fidelity problem from another cause: ww is cold per-build caches, yf is sequential per-binary sampling; both fixes touch the bench_capture main loop |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ug/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ww/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-y6.9.1.1 (capture-births phase of epic bob-cli-y6.9.1), PROPOSED FOLLOW-UP note #2. Triaged by the bob-cli-y6.9.1 land agent.

Root cause. `scripts/dev/bench_capture` (main loop, ~lines 989-1052) runs every lane's warmup and measured samples for the first binary, then every lane for the second. With the default `--runs 5`, any drift during the run (thermal state, page cache, background load) lands entirely on one side of an A/B comparison. Nothing interleaves base and changed samples.

Evidence. While measuring b779151f (capture births) against base 8e9839b5 on athena, the first default 5-run A/B reported dry-run-plain +34.6% and +10% on parse/rewrite lanes the change never touched. That would trip the `decisions:capture-keystrokes-have-latency-budgets` landing gate (>20% regression blocks). The numbers vanished at 15-25 runs and under hyperfine with matched cache state (base 11.3 ms vs 11.7 ms). The final commit body records the 15-run table.

Fix. Interleave binaries per sample inside each lane (A, B, A, B ...; each binary keeps its own private cache), or alternate per-lane binary order, and raise the default `--runs` when two or more `-b` binaries are given. Update `docs/develop/capture-performance.md` to match.

Related, not duplicate: bob-cli-ww (both A/B sides run cold because seeded caches come from the installed bob; fix is cache warming, not sample ordering) and bob-cli-ug (stale shared release binaries).

---

\## Bug

- **Location:** `scripts/dev/bench_capture main sample loop (for binary in binaries: ... for lane in selected: warmup + runs)`

Build base and changed release binaries, run BOB_DIR=~/bob scripts/dev/bench_capture --json -b <base> -b <changed> with default --runs 5 a few times: untouched lanes swing 10%+ and plain lanes 30%+ between runs; at --runs 15-25 or with interleaved hyperfine the gap disappears.

Capture latency gates (decisions:capture-keystrokes-have-latency-budgets) can block or wave through landings on noise; agents must hand-run extra samples or hyperfine to trust a lane.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-yf: bench_capture A/B runs each binary's samples in one sequential block, so 5-run comparisons report phantom regressions [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.9.1.land][1] | Verify links and status after a timed-out link add | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.land/README.md

<!-- sase:referenced-by:end -->
