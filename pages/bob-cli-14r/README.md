# Bead: bob-cli-14r — Mac Capture copy-sequence test sometimes misses its last write on Linux

[Bead Pages](../README.md) / bob-cli-14r

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13m.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 10:04:29 EST

## Description

\## Flake report

- **Test:** `CaptureCoreTests.CaptureCopyTextSequenceTests::testNewCopySequenceCancelsTheOlderSequence`
- **Repro:** `swift test --filter CaptureCopyTextSequenceTests (repeat 40 times)`

Fails and then passes on unchanged source, alone and in the full portable suite on Linux. Three agents saw it: 2 of 40 runs (bob-cli-12c.1.2 note 1, upstream 9b1d49c8), 3 of 40 runs (bob-cli-13m.1.6 note 2, 300d4f81), and 4 of 40 runs, 8 at a time (bob-cli-13o.4, 7ea8cb49, which also saw testCopiesInReverseOrderWithTheHistoryInterval fail once). I did not rerun it; I read the test at 3373c733 and it is unchanged.

Cause: the test yields 8 times (`Task.yield()`) and then asserts on three writes, so under load the last one can land after the assertion. Fix: await the sequence's own task, or wait for `writes.count == 3` with a time limit, in both tests.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-14r: Mac Capture copy-sequence test sometimes misses its last write on Linux [open]"]
```
