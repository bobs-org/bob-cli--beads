# Bead: bob-cli-yq — JS freshness writers accept a mid-run ^id that Rust and docs/freshness.md §3 reject

[Bead Pages](../README.md) / bob-cli-yq

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md) · **Size:** medium
**Created:** 2026-12-15 09:06:40 EST

## Description

Proposed by bob-cli-y6.7 (PROPOSED FOLLOW-UP note #2), triaged by the bob-cli-y6 land agent. Pre-existing (f47be84e); not caused by bob-cli-y6.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-ledger-tools/src/080a-freshness-trailing-run.js freshnessTrailingRun midRunBlock; src/native/freshness/placement.rs trailing_run; docs/freshness.md §3`

bob-ledger-tools `src/080a-freshness-trailing-run.js` `freshnessTrailingRun(text, { midRunBlock: true })` (used by the freshness writers, line ~253) keeps the f47be84e repair that treats a `^id` inside the trailing run as a suffix element (for lines like `A ^id [unblocked:: D]`). Rust `src/native/freshness/placement.rs` `trailing_run` and `docs/freshness.md` §3 accept only one trailing `^id`. taskInstants (bob-cli-y6.7) deliberately uses the contract scan (midRunBlock off) so the resolver matches Rust, but freshness writers still place differently from Rust on lines like `A ^id [created:: D]`.

Either document the JS repair in docs/freshness.md §3 with a shared placement vector that Rust also honours, or drop it in favour of `bob task tidy` repairing such lines.


A freshness stamp written in Obsidian and one written by bob land in different places on the same line.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-yq: JS freshness writers accept a mid-run ^id that Rust and docs/freshness.md §3 reject [ready]"]
```
