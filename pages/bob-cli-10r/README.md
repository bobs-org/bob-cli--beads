# Bead: bob-cli-10r — Measure Mac Took settled preview against a matched pre-card baseline

[Bead Pages](../README.md) / bob-cli-10r

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-109.6.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.6.1.land/README.md) · **Size:** small
**Created:** 2026-12-17 22:15:23 EST

## Description

\## Feature proposal

With Bryan arrange a Mac session via /sase_questions. Use /sase_repo for bob-mac-capture, follow AGENTS.md and docs/diagnostics.md. Compare pre-card app 67e35cf0 with the finished Took build (record SHA, panel originally b97b543c). Keep the same release Bob supporting past_record, fixture vault, edits, and ordinary-draft control across both builds. Use the eligible !dev:task case in Scripts/generate-took-fixtures.sh. Capture separate Mac signpost samples with Scripts/capture-perf-report for preview-settled and keystroke-to-paint, record versions, counts, p50/p95, relative change and lane process counts. Report any preview p95 above 150 ms or regression above 20% under decisions:capture-keystrokes-have-latency-budgets. The unpaired n=4 preview sample from bob-cli-109.6.1.1 #1 cannot be used as a matched baseline.

plan:202612/mac_took_step.md and plan:202612/took_card.md §7.6 explicitly defer the paired benchmark if no live session is available. The existing generic and route-menu tasks can share a session but cover different workloads. This requires only a specific measurement with existing tooling.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10r: Measure Mac Took settled preview against a matched pre-card baseline [open]"]
```
