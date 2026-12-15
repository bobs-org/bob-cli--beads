# Bead: bob-cli-w5 — Legacy synthetic editor cursor CPU gate exceeds 6.5 ms on apollo under load

[Bead Pages](../README.md) / bob-cli-w5

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-w4.land` · **Size:** large
**Created:** 2026-12-09 09:32:23 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-um][1] | Distinguishes the legacy 6.5 ms cursor gate from the resolved expanded 34.5 ms gate |
| related | [bead:bob-cli-vq][2] | Same benchmark file, but w5 is the legacy synthetic 6.5 ms cursor node and vq is expanded-workload host normalization |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-um/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vq/README.md

<!-- sase:links:end -->

## Description

Investigate scripts/test-editor-update-cpu-performance.cjs test "synthetic editor updates fit CPU budgets (typing vs cursor)". The legacy CURSOR_BUDGET_MS=6.5 comes from six athena-only calibration runs (source lines 2160-2167); the failure occurred on apollo. Determine whether measurement noise, host/runtime differences, or real work growth causes the miss. Preserve production-path coverage and the deliberately-expensive-update regression check; do not simply loosen the budget. No active epic in the current in-progress inventory owns a demonstrated causal change. Same-file neighbors: bob-cli-vq covers expanded-budget host normalization, bob-cli-um resolved the old expanded 34.5 ms ceiling; neither covers this legacy 6.5 ms node.

---

\## Flake report

- **Test:** `scripts/test-editor-update-cpu-performance.cjs::synthetic_editor_updates_fit_CPU_budgets`
- **Repro:** `node --test --test-name-pattern="synthetic editor updates fit CPU budgets" scripts/test-editor-update-cpu-performance.cjs`

Phase bob-cli-w4.1 note #1 reports legacy synthetic cursor CPU 7.39 ms > 6.5 ms on bob-plugins 7209b9eb under loaded apollo. Phase w4.2 then reports test:perf 48/48 passing. Lander serial rerun on 0d01a738 (Node 24.15.0, apollo load 6.7/5.7/6.3) passes 1/1: cursor best 5.85, median 6.65, p95 7.49 ms/op, samples [6.99,7.05,7.49,5.85,6.49,6.03,6.65]; typing best 10.70 <12.5. The benchmark file is unchanged from 7209b9eb through 0d01a738 and intervening plugin commits only touch Schema Card code. Observed: one attributed full-suite failure, one later phase full-suite pass, one lander serial pass; no fresh lander failure and no controlled unchanged-whole-tree fail/pass pair. Reproduce repeatedly at a fixed SHA before calling this a stable product regression.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-w5: Legacy synthetic editor cursor CPU gate exceeds 6.5 ms on apollo under load [ready]"]
```
