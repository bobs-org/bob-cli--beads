# Bead: bob-cli-103 — Reading copies join as text not kept when the keep clock runs ahead of intake's capture clock

[Bead Pages](../README.md) / bob-cli-103

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-z0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.land/README.md) · **Size:** medium
**Created:** 2026-12-16 08:21:46 EST

## Description

\## Bug

- **Location:** `bob snapshots keep (BOB_NOW-stamped version captured) vs inline intake capture timestamps; snapshots history reading/version join`

Proposed by bob-cli-z0.16 (note #6), triaged by the bob-cli-z0 land agent. In a scratch Git vault with BOB_NOW=08:00 -0500 and the host clock at 07:35: snapshots keep wrote versions at 13:00Z, but inline intake dated the first PDF 12:35Z and the retry 12:43Z. After the second print both readings showed text not kept, despite three verified versions. Reproduced twice. Advancing fixture time between keeps, while keeping it earlier than host time, gave the expected v1/v3 joins. Find why the join depends on capture order (digest join plus a time guard?), check the intake timestamp source, and decide whether readings should join by digest regardless of clock order.

Mostly a fixture hazard (BOB_NOW controls the keep but not intake). A real cross-host clock skew between a keeping host and a printing host could hit the same text-not-kept mislabel.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-103: Reading copies join as text not kept when the keep clock runs ahead of intake's capture clock [open]"]
```
