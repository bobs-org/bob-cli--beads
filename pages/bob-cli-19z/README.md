# Bead: bob-cli-19z — Prose inline tests take the real vault lock, so a running vault sync makes them fail

[Bead Pages](../README.md) / bob-cli-19z

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19i.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19i.1.land/README.md) · **Size:** small
**Created:** 2026-12-29 00:20:43 EST

## Description

Proposed by `bob-cli-19i.1.1` (note #2) and traced in source by the `bob-cli-19i.1` land agent at bob-cli da31297bd. The epic does not touch this code.

**Root cause.** `run_inline_cli` (`src/native/prose/convert/inline.rs:1307`) runs `bob prose inline -w` inside the test process without setting `BOB_VAULT_SYNC_LOCK_FILE`. The write takes `ob::default_lock_file()`, which is the real `$XDG_RUNTIME_DIR/bob_sync.lock`. While the host runs `bob vault-sync`, the test waits 3 s and gets `lock_busy`. The reverse is also possible: these tests hold the lock that real syncs need.

**Fix.** Set `BOB_VAULT_SYNC_LOCK_FILE` to a path inside the test's own temp directory with `TestEnvGuard` (`src/native/env.rs`), as `ob.rs`, `vault_sync.rs` and `vault_cache.rs` tests do. Every write test in this module uses the helper. Check whether other in-process write tests have the same gap. A rough scan for `-w` tests with no lock override found only this file.

---

\## Flake report

- **Test:** `native::prose::convert::inline::tests::inline_write_recovers_after_an_injected_crash`
- **Repro:** `cargo test --lib native::prose::convert::inline::tests::inline_write_recovers_after_an_injected_crash (while bob vault-sync holds its lock)`

Failed once at inline.rs:1572 with lock_busy after 3000 ms in tool run 6f70ba385ebcca32cee996b5065ef330 (apollo, 2026-12-28), while the host ran bob vault-sync. Passed 20 of 20 alone. The land agent confirmed the lock path in source but did not rerun the test.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-19z: Prose inline tests take the real vault lock, so a running vault sync makes them fail [open]"]
```
