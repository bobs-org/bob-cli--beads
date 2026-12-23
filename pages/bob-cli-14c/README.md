# Bead: bob-cli-14c — Guide recovery when a landed Mac check misses its runner after master advances

[Bead Pages](../README.md) / bob-cli-14c

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-13b.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13b.land/README.md) · **Size:** large
**Created:** 2026-12-23 07:31:02 EST

## Description

Both copies of macos-ci-check still intentionally stop in Follow.retry when master moved. See test_landed_does_not_retry_a_superseded_run. Mac Capture runs 51201729039 (73945f1e), 51204048254 (ce274e64), 51221515401 (800664b4) and 51229999002 (faa671f2) had runner misses. 51236207241 on 562830e3 eventually passed. A later green descendant is distinct evidence. Keep the exact push result, never hide a failure, and preserve --landed --fresh, release checks and the same-file rule. Cover both gate copies and their offline tests.

---

\## Feature proposal

When a confirmed no-runner miss cannot be retried, identify a newer master run containing the landed SHA and print the tested SHA and URL. Evaluate whether explicitly following it is appropriate without calling different files an exact pass.

The approved bob-cli-13b plan explicitly kept --landed behavior unchanged. The old retry guard predates the one-job layout.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-14c: Guide recovery when a landed Mac check misses its runner after master advances [open]"]
```
