# Bead: bob-cli-13x — Refuse a capture that gives a child bullet the same ID as a new task

[Bead Pages](../README.md) / bob-cli-13x

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-134.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-134.1.land/README.md) · **Size:** medium
**Created:** 2026-12-23 02:57:43 EST

## Description

\## Bug

- **Location:** `src/native/capture/batch.rs, plan of the new task block and reject_duplicate_block_id in capture/pomodoro_adjust.rs`

In a scratch vault with home.md containing ## Tasks, run bob capture on `A thing @home^buy`, a blank line, `B thing @home` then `- note ^buy` on the following line. At 1870c8747 capture succeeds with two ^buy anchors. The existing check compares an incoming parent ID to previous text, missing IDs embedded in child text. Reject newly introduced conflicts atomically including the reverse order. Test dry-run and real capture, ordinary quoted/code examples and identical IDs in different destinations.

Two blocks answer to [[home#^buy]]. The same-capture picker already disables the colliding task in this example. This is a separate capture writer issue.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-13x: Refuse a capture that gives a child bullet the same ID as a new task [open]"]
```
