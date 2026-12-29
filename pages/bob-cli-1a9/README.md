# Bead: bob-cli-1a9 — sase-core clippy fails on Rust 1.95 in two places, one of them an assert that is always true

[Bead Pages](../README.md) / bob-cli-1a9

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19n.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.land/README.md) · **Size:** small
**Created:** 2026-12-29 10:45:21 EST

## Description

Proposed by `bob-cli-19n.1.4` (note 3), triaged by the `bob-cli-19n.1` land agent.

With Rust 1.95.0, the version on apollo, clippy with `-D warnings` stops on two places in sase-core that nobody had changed. Both are still on master `e83db1f5`:

- `crates/sase_core/src/agent_scan/index/lookup_recovery.rs`, near line 310: `nonminimal_bool`.
- `crates/sase_core/src/editor/sase_block/analyze_tests.rs`, in `work_task_colon_payload_supplies_bead_id`: `assert!(!worker.prompt_omitted || true)`, `overly_complex_bool_expr`.

The second one is a real gap: the assert is always true, so it tests nothing. Give it the condition it was meant to check and simplify the first. CI passes on the same code, so its toolchain does not flag them. Also decide whether sase-core should pin a toolchain, so that local checks and CI agree.

The `set_var` and `remove_var` errors in the same run are a different problem, `bob-cli-11l`.

---

\## Bug

- **Location:** `sase-core: crates/sase_core/src/editor/sase_block/analyze_tests.rs and crates/sase_core/src/agent_scan/index/lookup_recovery.rs`

With Rust 1.95.0, set CLIPPY_CONF_DIR to an empty folder and run cargo clippy -p sase_core --all-targets -- -D warnings.

sase tool run check cannot pass in sase-core on apollo, and one test checks nothing.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1a9: sase-core clippy fails on Rust 1.95 in two places, one of them an assert that is always true [open]"]
```
