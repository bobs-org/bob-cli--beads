# Bead: bob-cli-1af — Pin BOB\_NOW in the task merge dry-run parity test

[Bead Pages](../README.md) / bob-cli-1af

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19n.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.land/README.md) · **Size:** small
**Created:** 2026-12-29 11:29:26 EST

## Description

Found by the `bob-cli-19n.1` land agent in a full `just check` on apollo on 2026-12-29, at `78fd7e28d` with only Markdown changed.

`merge_dry_run_matches_live_except_for_writes` runs `bob task merge` twice, first dry and then live, and compares the results. Both runs use the real clock. The dry run stamped `created_at:: 2026-12-29T16:08` and the live run `16:09`, so the comparison failed. It passed at once when run again.

Fix: set `BOB_NOW` for both runs, as `bob-cli-hf` did for the highlights test. `configured()` in `tests/cli/task_merge.rs` builds the command, so check whether other tests in that file compare two runs too.

---

\## Flake report

- **Test:** `cli::task_merge::merge_dry_run_matches_live_except_for_writes`
- **Repro:** `just check`

1 failure in one full loaded run (16:08 against 16:09), then 1 pass alone on the same tree. It can fail whenever the two runs fall in different minutes.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1af: Pin BOB_NOW in the task merge dry-run parity test [open]"]
```
