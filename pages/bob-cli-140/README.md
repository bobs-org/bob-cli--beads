# Bead: bob-cli-140 — Resolve the ambiguous staged\_note\_index glob import before Rust makes it an error

[Bead Pages](../README.md) / bob-cli-140

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-13d.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13d.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 03:28:08 EST

## Description

Proposed by `bob-cli-13d.1.1` (note #2) and reproduced by the `bob-cli-13d.1` land agent at bob-cli 238b9d85d. That epic did not touch these files.

Building the library tests prints a future-incompatibility warning, `ambiguous_glob_imports` (rust-lang/rust#114095), which a later Rust release turns into an error:

- `src/native/capture/mod.rs` imports `dependencies::*` (line 160) and `task_complete::*` (line 196). Both export a `staged_note_index`, and the two take their arguments in a different order.
- The test module in `src/native/capture/note_graph_facts.rs` (line 195, added by 684995b78 for `bob-cli-11x`) calls the bare name through `use super::*`.

Fix: call `super::super::dependencies::staged_note_index` there, or import it by name, as `capture/snooze.rs` does. Renaming one of the two functions would stop it coming back.

The same build prints one more warning, a no-op `front.clone()` in the tests at `src/native/records/render.rs:3627`. It can go in the same change.

---

\## Bug

- **Location:** `src/native/capture/note_graph_facts.rs:195 and src/native/capture/mod.rs:160,196`

Run 'cargo test --lib --no-run' on a clean target directory and read the ambiguous_glob_imports warning, or run 'cargo report future-incompatibilities' after it.

Every clean test build warns, and a future Rust toolchain will refuse to compile bob-cli's tests.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-140: Resolve the ambiguous staged_note_index glob import before Rust makes it an error [open]"]
```
