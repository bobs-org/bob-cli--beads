# Bead: bob-cli-xo — warm\_task\_facts\_rehydrate\_clock\_and\_dependency\_state depends on ctime moving within 4 ms

[Bead Pages](../README.md) / bob-cli-xo

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-x9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-x9.land.md) · **Size:** small
**Created:** 2026-12-12 20:16:22 EST

## Description

Proposed by bob-cli-x9.1 (PROPOSED FOLLOW-UP note #1), triaged by the bob-cli-x9 land agent. The failure rates are the phase's; the land agent read the test and agrees with the cause.

**Root cause.** The test rewrites `A.md` at the same size and restores the old mtime, so only ctime can tell the vault cache that the file changed. Kernel ctime on athena steps in 4 ms ticks. An in-process warm run can finish inside one tick, so the fingerprint is identical and the stale facts are reused.

**Fix (test only).** Change the file size, or give the rewrite a different old mtime, or wait until ctime moves.

---

\## Flake report

- **Test:** `src/native/dataview/tasks/index.rs::warm_task_facts_rehydrate_clock_and_dependency_state
`
- **Repro:** `RUST_TEST_THREADS=1 <lib test binary> vault_cache:: tasks::index::
`

Failed once (`assertion failed: !second_dependent.is_blocked`) in a full `just check` at f28ff13b plus test-only edits, and passed in the next run. With the repro command it failed 54 of 300 runs. Run alone it failed 0 of 300.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xo: warm_task_facts_rehydrate_clock_and_dependency_state depends on ctime moving within 4 ms [ready]"]
```
