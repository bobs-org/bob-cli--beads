# Bead: bob-cli-14o — bench\_capture's vault check is slow and stops the run when vault-sync commits

[Bead Pages](../README.md) / bob-cli-14o

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13m.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 10:04:01 EST

## Description

\## Bug

- **Location:** `scripts/dev/bench_capture, invoke() and git_status()`

Load `scripts/dev/bench_capture` and read `invoke()`: it runs `git status --porcelain` on the vault before and after every command, warmups included, and stops when the text differs from the first check.

1. Run any lanes with BOB_DIR on the live vault. When vault-sync commits an edited note between two commands, the status text changes and the run ends with "vault Git status changed while running ...", although the benchmarked command wrote nothing.
2. Run 7 lanes x 20 runs x 2 binaries on a 5.3 GB vault snapshot. It took 11m25s, while the timed commands take 6-28 ms each.

Fix: check once per lane, and tell an outside change from a write by the command (for example, compare HEAD as well and retry the lane), or let the script make the shallow snapshot itself. Keep the read-only guarantee and extend scripts/dev/test_bench_capture.py.


Agents work around it with a shallow vault clone and wait minutes for milliseconds of timing.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-14o: bench_capture's vault check is slow and stops the run when vault-sync commits [open]"]
```
