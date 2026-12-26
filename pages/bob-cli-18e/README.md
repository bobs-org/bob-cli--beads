# Bead: bob-cli-18e — One bob capture --dry-run reads and parses the config 15 times

[Bead Pages](../README.md) / bob-cli-18e

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16k.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.land/README.md) · **Size:** medium
**Created:** 2026-12-26 17:47:58 EST

## Description

Proposed by bob-cli-16k.1.7 (note #3) and reproduced by the bob-cli-16k.1 land agent on apollo.

That phase measured the cost with a 20 KB config (the live one is 22 KB): the preview takes p50 48 ms, against 21 ms with a one-line config on the same vault. More than half of a settled preview is repeated config parsing. The epic added one read; the other 14 are older.

**Direction.** Read and parse the config once per capture run and share it, as `src/native/lane_facts.rs` already does for its own two settings. Keep each reader's own error and warning behavior, and keep the config in the inputs that are checked again before a write. Measure with `scripts/dev/bench_capture` before and after, as `decisions:capture-keystrokes-have-latency-budgets` asks.

---

\## Bug

- **Location:** `src/native/capture (every reader of the Bob config in one capture run)`

In a scratch vault with a task ^ship in work.md, run: BOB_CONFIG_FILE=<copy of the config> strace -f -e trace=openat -o st bob capture --dry-run "@work+ship TODO: verify". The trace shows 15 opens of the config, all in one process.

Every live capture preview is slower than it needs to be, and more so as the config grows.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-18e: One bob capture --dry-run reads and parses the config 15 times [open]"]
```
