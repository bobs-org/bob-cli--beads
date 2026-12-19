# Bead: bob-cli-116 — sase-rustc-wrapper hits sccache SUN\_LEN socket-path limit in deep agent workspaces, breaking cargo runs from bob-plugins tests and docs:check

[Bead Pages](../README.md) / bob-cli-116

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-114.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-114.land/README.md) · **Size:** large
**Created:** 2026-12-19 15:53:49 EST

## Description

Proposed by `bob-cli-114.3` (note #2) and `bob-cli-114.5` (notes #1 and #2); triaged by the `bob-cli-114` land agent.

Two separate `bob-cli-114` phase runs on Athena (`muse/muse-spark-1.3-contributor`) hit `sccache: error: path must be shorter than SUN_LEN` inside `/home/bryan/bin/sase-rustc-wrapper` at `rustc -vV`, before any crate code compiled:

- `bob-cli-114.3` note #2: `scripts/test-ledger-tools-task-tags.cjs` bob-cli parity case (`cargo run -q -- tags -f json`) failed with `sase-rustc-wrapper` / `sccache` `SUN_LEN` error at `rustc -vV`.
- `bob-cli-114.5` note #1: same `test-ledger-tools-task-tags.cjs` parity case exited 2 with no output (`sccache: error: path must be shorter than SUN_LEN`).
- `bob-cli-114.5` note #2: `bob-plugins` `npm run docs:check` passed links, fragments, edit-links, and search, then failed its final executable-tutorial `cargo` build of `bob` with the same `sccache` `SUN_LEN` socket-path error.

In `bob-cli-114`'s land workspace (`bob-cli_11`, running outside `muse`), `node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-ledger-tools-task-tags.cjs` passed 15/15 and `/home/bryan/bin/sase-rustc-wrapper rustc -vV` succeeded against `/mnt/poseidon/sccache/sccache.sock`, indicating the socket-path overflow depends on the agent/workspace runtime environment (for example when `sccache` constructs a socket path under a deeply nested workspace or agent temp/runtime directory, or when `muse`'s environment overrides socket/runtime paths).

Investigation needed: determine which path exceeds `SUN_LEN` when `sase-rustc-wrapper` invokes `sccache` under affected agent workspaces, and ensure `sase-rustc-wrapper` (in `chezmoi`'s `home/bin/executable_sase-rustc-wrapper` / `home/lib/poseidon_cache.sh`) either keeps all `sccache` socket paths strictly below `SUN_LEN` or safely falls back to direct `rustc` when the socket path would overflow.

---

\## Bug

- **Location:** `/home/bryan/bin/sase-rustc-wrapper (chezmoi home/bin/executable_sase-rustc-wrapper, home/lib/poseidon_cache.sh)`

Run bob-plugins test-ledger-tools-task-tags.cjs or npm run docs:check executable tutorial in an affected muse agent workspace where sase-rustc-wrapper invokes sccache with a socket path exceeding SUN_LEN (rustc -vV exits 2 with 'sccache: error: path must be shorter than SUN_LEN').

Blocks cargo-backed bob-plugins unit tests (test-ledger-tools-task-tags.cjs) and npm run docs:check executable tutorials for affected agents before any crate code compiles.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-116: sase-rustc-wrapper hits sccache SUN_LEN socket-path limit in deep agent workspaces, breaking cargo runs from bob-plugins tests and docs:check [open]"]
```
