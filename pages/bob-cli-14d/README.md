# Bead: bob-cli-14d — Run the offline macos-ci-check tests in parallel in check-scripts

[Bead Pages](../README.md) / bob-cli-14d

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-13b.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13b.land/README.md) · **Size:** medium
**Created:** 2026-12-23 07:31:11 EST

## Description

Both justfiles still invoke test_macos_ci_check.py serially. The suite now has 121 tests. Partition by test ID in isolated processes with bounded concurrency, propagate failures and verify the same cases run exactly once. Preserve deterministic clocks, fixture isolation and serial debugging. Check for load-sensitive timing in bob-cli-ok. Benchmark both check-scripts recipes and compare both copies of the suite.

---

\## Feature proposal

Speed up the identical Python suites in scripts/dev and Mac Capture Scripts with bounded parallel execution of the subprocess-heavy cases.

bob-cli-13b changed production wait and reuse logic. This only reduces local and Linux test time, independently of the Swift shards.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-14d: Run the offline macos-ci-check tests in parallel in check-scripts [open]"]
```
