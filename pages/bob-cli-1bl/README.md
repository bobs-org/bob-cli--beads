# Bead: bob-cli-1bl — task\_agent\_ids warm-cache test sometimes parses agent notes again under parallel lib tests

[Bead Pages](../README.md) / bob-cli-1bl

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1az.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.land/README.md) · **Size:** small
**Created:** 2026-12-31 10:30:17 EST

## Description

`native::task_agent_ids::tests::only_changed_agent_notes_are_opened_again` (`src/native/task_agent_ids/tests.rs:218`, added by 3e40f4ec4) can fail its `warm` assertion when lib tests run in parallel. The test loads twice and expects the second load to parse no agent note. That holds only if the first load wrote its cache.

Likely root cause, read from the code and not reproduced: `ob::try_admit_cache_write` (`src/native/ob.rs`) takes a process-wide lock with `try_lock`. While another test holds it, a load skips its cache write, which is correct outside tests. The next load is then cold again.

The same cause was proven for `native::notebooks::snapshot::tests::filing_fills_a_cold_cache_and_reads_edits_without_rewriting_it`. The bob-cli-1az.1 land agent held the lock from another thread, saw the test fail, and fixed it by loading until the cache is filled. `ensure_cache_ready` in `src/native/capture_complete/tests/marks.rs` does the same. Give this test the same wait before it asserts `warm` and before its later counts. A shared test helper may serve all three.

Named while triaging bob-cli-1az.1.3 (note 2), which could not name the test because its log had been rotated.

---

\## Flake report

- **Test:** `native::task_agent_ids::tests::only_changed_agent_notes_are_opened_again`
- **Repro:** ``

Failed once in tool run 59bd71487a195bbb2b6a8d65ba66bdc9 (11,810 passed, 1 failed; left == right failed: warm). The same lib binary then passed three full runs of 11,811 tests, and full checks ef4532f6c7e4dce10732bb9dc623257b and d85e920562a0df4fe4970acab873a90d passed. Seen only in parallel runs.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1bl: task_agent_ids warm-cache test sometimes parses agent notes again under parallel lib tests [open]"]
```
