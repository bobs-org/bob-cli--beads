# Bead: bob-cli-1b1 — A capture preview with the Move card takes 10 s on a large note against a 150 ms budget

[Bead Pages](../README.md) / bob-cli-1b1

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1aq.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1aq.1.land/README.md) · **Size:** large
**Created:** 2026-12-30 17:12:30 EST

## Description

Proposed by `bob-cli-1aq.1.1` (note #2) and triaged by the `bob-cli-1aq.1` land agent.

A capture preview that shows the Move card is far over the 150 ms settled-preview budget. Phase 1 measured 10 to 11 s on apollo with a release build for a move out of sase.md and about 3.6 s out of cash.md. The clean base 6a5b0d2c3 measured the same, so `agent_ids` did not cause it. The land agent reproduced it on 525aa8ab5 with a debug build: 28 s with `- ^^` against about 5.6 s for the same draft without it.

Not profiled yet. A place to start is the row loop in `src/native/capture/move_choice.rs`, which predicts the consequence of each move choice for each row. Keep the row contract and confirmation digests unchanged.

---

\## Bug

- **Location:** `src/native/capture/move_choice.rs`

On the real vault: `bob capture -d -f json -- $'Make packet @sase^x@\n- ^^'`. Compare it with `bob capture -d -f json -- 'Make packet @sase^x@'`.

Every settled preview of a draft with a Move card waits seconds on sase.md.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1b1: A capture preview with the Move card takes 10 s on a large note against a 150 ms budget [open]"]
```
