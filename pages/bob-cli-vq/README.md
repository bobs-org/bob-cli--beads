# Bead: bob-cli-vq — Host-normalize the expanded editor CPU gate ceilings so athena-only regressions fail

[Bead Pages](../README.md) / bob-cli-vq

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.19.7.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.land.md) · **Size:** medium
**Created:** 2026-12-07 10:52:41 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-vp][1] | Both change the expanded editor CPU ceilings in scripts/test-editor-update-cpu-performance.cjs; whichever lands second recalibrates on top of the first |
| related | [bead:bob-cli-w5][2] | Same benchmark file, but w5 is the legacy synthetic 6.5 ms cursor node and vq is expanded-workload host normalization |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vp/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-w5/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bob-cli-s9.19.7.5 (note #3, PROPOSED FOLLOW-UP), triaged by the bob-cli-s9.19.7 land agent.

\## What is wrong

Repo: bob-plugins (linked). cb36bb34 recalibrated the expanded editor CPU ceilings in `scripts/test-editor-update-cpu-performance.cjs` (EXPANDED_BUDGETS_MS) as one host-independent set: the max accepted run-best over athena and apollo x1.25, giving typing 73, cursor+scroll 54, selection 3.5, and viewport 55 ms. Apollo is 1.5-1.7x slower per op than athena, so apollo's copied-Node-22 runs set every maximum. That leaves athena 1.9-2.3x headroom: an athena-only regression of up to about 90% passes. On 2026-12-07 athena measured cursor+scroll best 25.3 ms against the 54 ms ceiling. Also noted: the legacy 12.5 ms typing ceiling passes on apollo native Node 24.15.0 but failed 2 of 3 quiet runs under the copied Node 22.14.0 process-wide clock.

\## Proposed change

Make the expanded ceilings host-normalized. Either key a per-host ceiling table by hostname, with a fallback to today's shared ceilings, or scale the ceilings by a short calibration microbenchmark the gate runs first. Keep every sample in docs/develop/editor-performance.md and the existing load gate. Do not loosen apollo.

---

\## Feature proposal

Use per-host expanded ceilings, from a hostname-keyed table or a calibration microbenchmark, instead of one max-over-hosts set.

The bob-cli-s9.19.7 editor-gate phase was specified to recalibrate one ceiling set as max run-best x1.25 over athena and apollo. Changing the gate's ceiling model is a separate tooling design.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vq: Host-normalize the expanded editor CPU gate ceilings so athena-only regressions fail [ready]"]
```
