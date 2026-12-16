# Bead: bob-cli-zc — albums::prose\_rules proptest an\_accepted\_write\_breaks\_nothing fails on a saved seed (b HostRequired)

[Bead Pages](../README.md) / bob-cli-zc

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-yz.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.land/README.md) · **Size:** medium
**Created:** 2026-12-15 23:29:28 EST

## Description

\## Context

bob-cli-yz.1 (note #1) ran `just check` on 2026-12-15 and the lib proptest
`albums::prose_rules` `an_accepted_write_breaks_nothing` failed on clean master.
It found seed `cc d15588048ded03c04e8e13b45522473d39e52e5fcb10e60183ebd5896a280a27`.

- Minimal input: start rows a..f, seeded with b `to_write fold memory`.
- Edits: {1: `x to_write fold memory`, 2: `x to_write anchor memory`}.
- Result: panic "b HostRequired" at `src/native/albums/prose_rules.rs:1277`.

It reproduced identically at base 2b6e14eb0 in a clean worktree with the same
regression seed. `prose_rules.rs` has not changed since 788b4d699, so the failure
stands on current master. The regression file was never committed.

Hypothesis, unverified: edit 1 rewrites b's line to identical text, so the
property counts b as `touched` and allows only HostParked. The rules emit
HostRequired, because placing anchor c does not cascade to fold b. If so, the
property's `touched` should mean "line changed", not "line appears in the edit
set". If not, ProseRules mis-classifies a fold that sits before a new anchor.

To reproduce, add the `cc` line above to the module's proptest regression file
and run the test.

Unrelated to capture: the module imports only `capture_language::record_ref::wikilink`.
Proposed by bob-cli-yz.1 (note #1). Triaged by the bob-cli-yz land agent.

---

\## CI failure

- **Node:** `src/native/albums/prose_rules.rs::tests::an_accepted_write_breaks_nothing`

The saved proptest seed cc d15588048ded03c04e8e13b45522473d39e52e5fcb10e60183ebd5896a280a27 reproduces the same panic (b HostRequired at prose_rules.rs:1277) on two trees, the bob-cli-yz.1 tree and clean base 2b6e14eb0 in a fresh worktree. A seeded proptest is deterministic, and the module has not changed since.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-zc: albums::prose_rules proptest an_accepted_write_breaks_nothing fails on a saved seed (b HostRequired) [open]"]
```
