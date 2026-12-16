# Bead: bob-cli-z7 — bob-plugins api.taskLinks typed-keystrokes p95 ≤ 12 ms perf test fails under host load

[Bead Pages](../README.md) / bob-cli-z7

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-z1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.land/README.md) · **Size:** small
**Created:** 2026-12-15 21:40:22 EST

## Description

Proposed by bob-cli-z1.4 (note #1, PROPOSED FOLLOW-UP), triaged by the bob-cli-z1 land agent. Not caused by bob-cli-z1: z1.4 did not touch this code path.

Repo: bob-plugins (linked). The test asserts a wall-clock p95 of at most 12 ms for typed keystrokes through api.taskLinks over 5,000 tasks. During z1.4's full `npm test` on 2026-12-15, under host load avg ~12, it failed once at 13.00 ms. Isolated reruns on the same tree passed at 8.00 ms and 7.83 ms. Observed: 1 fail, 2 passes; fail rate under parallel full-suite load unknown; serial (isolated) runs pass.

Likely cause: a wall-clock p95 budget with no host-load gate. Unlike scripts/test-editor-update-cpu-performance.cjs, this file reads no os.loadavg(). Make it robust to shared-host load (for example a load gate, a CPU-time clock, or best-of-N), keep the 12 ms product budget meaningful, and do not simply loosen it.

---

\## Flake report

- **Test:** `scripts/test-block-id-prompt-task-links-api-performance.cjs::api.taskLinks_typed_keystrokes_p95_takes_at_most_12_ms_over_5000_tasks`
- **Repro:** `node --test --test-name-pattern='api.taskLinks typed keystrokes' scripts/test-block-id-prompt-task-links-api-performance.cjs`

Proposed by bob-cli-z1.4 (note #1, PROPOSED FOLLOW-UP), triaged by the bob-cli-z1 land agent. Not caused by bob-cli-z1: z1.4 did not touch this code path.

Repo: bob-plugins (linked). The test asserts a wall-clock p95 of at most 12 ms for typed keystrokes through api.taskLinks over 5,000 tasks. During z1.4's full `npm test` on 2026-12-15, under host load avg ~12, it failed once at 13.00 ms. Isolated reruns on the same tree passed at 8.00 ms and 7.83 ms. Observed: 1 fail, 2 passes; fail rate under parallel full-suite load unknown; serial (isolated) runs pass.

Likely cause: a wall-clock p95 budget with no host-load gate. Unlike scripts/test-editor-update-cpu-performance.cjs, this file reads no os.loadavg(). Make it robust to shared-host load (for example a load gate, a CPU-time clock, or best-of-N), keep the 12 ms product budget meaningful, and do not simply loosen it.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-z7: bob-plugins api.taskLinks typed-keystrokes p95 ≤ 12 ms perf test fails under host load [open]"]
```
