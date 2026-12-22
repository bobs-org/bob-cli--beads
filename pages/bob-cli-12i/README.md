# Bead: bob-cli-12i — Opt-in -O completion payload for (( exceeds its 300 KB budget (309,725 bytes, 665 rows)

[Bead Pages](../README.md) / bob-cli-12i

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-11y.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.land/README.md) · **Size:** large
**Created:** 2026-12-22 01:24:36 EST

## Description

`docs/develop/capture-performance.md` budgets the opt-in `--open-first` completion payload at under 300 KB. The `((` list is now over it, and grows with every open task:

- `bob capture-complete -O` for `((`: 309,725 bytes, 665 rows. The binary from before epic bob-cli-11y gives the same bytes, so the epic did not cause this.
- The Pull-In reason band's `-L -T -O` request: 317,473 to 318,025 bytes, about 681 rows.

That is roughly 465 bytes per row. Decide whether to trim per-row fields the clients do not use or to restate the budget per row; the plan for epic bob-cli-11y left the choice open on purpose. `scripts/dev/bench_capture` has a `(( -O` lane.

Proposed by bob-cli-11y.1 (note #1). Triaged by the bob-cli-11y land agent.

---

\## Bug

- **Location:** `src/native/capture_complete/model.rs (wikilink_task rows), docs/develop/capture-performance.md`

bob capture-complete -O -c 6 -f json -- "See ((" | wc -c on the live vault: 309,725 bytes for 665 rows.

Every (( open and every debounced Pull-In edit decodes more than the budget allows, and the size grows with open tasks.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-12i: Opt-in -O completion payload for (( exceeds its 300 KB budget (309,725 bytes, 665 rows) [open]"]
```
