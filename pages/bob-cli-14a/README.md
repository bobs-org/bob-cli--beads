# Bead: bob-cli-14a — Speed up Mac Capture panel tests and run both shards safely on one Mac in parallel

[Bead Pages](../README.md) / bob-cli-14a

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-13b.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13b.land/README.md) · **Size:** large
**Created:** 2026-12-23 07:30:39 EST

## Description

Requested by bob-cli-13b, speedup_task=yes. Mac Capture run 51139725107 spent 8m11s and 9m37s in the shards, with 32m04s on a Mac. See bob-mac-capture docs/develop/ci.md and the 14-day shard reports. Measure the slow tests and the effect of each change. Keep real process integration coverage, both 20-minute watchdogs, exact-once coverage, independent failures, hang samples and render fixtures. Scripts/ci-test-shards stop_hung currently uses pkill -x xctest, so isolate each shard and its cleanup before concurrency. Account for the fake-bob lock changes in 97399d02 and preserve the lock regressions.

---

\## Feature proposal

Replace Tests/Fixtures/fake-bob shell launches in panel tests with an in-process double where feasible, replace fixed sleeps with bounded readiness waits, then run both shards side by side on one build on one Mac. Compare test and total run time on Apple silicon.

bob-cli-13b kept the existing tests and sequential shards while fixing repeated queue waits. Test design and process isolation need a separate plan.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-14a: Speed up Mac Capture panel tests and run both shards safely on one Mac in parallel [open]"]
```
