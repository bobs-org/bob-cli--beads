# Bead: bob-cli-ve — sase TUI warmup GC test intermittently sees a leftover FinalizerInventoryWorkerResult

[Bead Pages](../README.md) / bob-cli-ve

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-vb.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vb.land.md) · **Size:** large
**Created:** 2026-12-06 21:37:14 EST

## Description

\## Flake report

- **Test:** `tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads`
- **Repro:** `sase tool run check (sase checkout, scoped test lane)`

Proposed by bob-cli-vb.3 (note #2). It failed once during the scoped sase tool run check for the blog-import phase, run e4ac5f4e5eae01a77c8c0cd24188c093, because a FinalizerInventoryWorkerResult payload was still alive after warmup release. It then passed when rerun on the clean tree. The bob-cli-vb lander reran it serially on sase master e6faa3a1b2 (ToolRun 0a459bdeb63ae103f8256793328891ab) and it passed in 17.3s. Observed fail rate is 1 failure across 3 runs, seen only under the parallel scoped check. No failure log was retained beyond the phase note.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ve: sase TUI warmup GC test intermittently sees a leftover FinalizerInventoryWorkerResult [ready]"]
```
