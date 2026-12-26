# Bead: bob-cli-18i — Move the pinned Rust toolchain to 1.100 or newer, then drop the unfinished-build helpers

[Bead Pages](../README.md) / bob-cli-18i

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-189--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-189.md) · **Size:** medium
**Created:** 2026-12-26 18:47:13 EST

## Description

`rust-toolchain.toml` pins 1.95.0. Before 1.100, rustc rewrites `thin-lto-past-keys.bin`
and `*.pre-lto.bc` in place, although a finished incremental session shares those files
with the next one through hard links. Killing rustc partway through `bob_cli` therefore
damages the last good session, and every later `just install` fails to link with
`undefined hidden symbol: … (.llvm.<number>)`.

- Symptom: rust-lang/rust#81280 (open).
- Fix: rust-lang/rust#159287, milestone 1.100.0. `bob-cli-189` repeated the interruption
  on a small crate with rustc 1.100.0, and the next build worked.

Steps:

1. Move the pin to 1.100 or newer, with `rust-version` in `Cargo.toml` if the project
   wants it to follow. The pin also drives CI, the Clippy gate in `justfile`, and the Mac
   builds, so expect new lints.
2. Check `bob-cli-140` first: a later Rust rejects that ambiguous glob import.
3. Delete `bob_drop_unfinished_build` and `bob_mark_build_finished` from
   `scripts/lib/bob_shell.sh`, their two calls in the `install` recipe,
   `UnfinishedBuildTests` in `scripts/lib/ci_build/tests/test_install.py`, and the
   "interrupted compile" paragraph in `docs/start/install.md`.

---

\## Feature proposal

Pin Rust 1.100 or newer and delete the just install workaround for interrupted incremental builds.

bob-cli-189 repairs just install. A new toolchain also changes CI, lints, and the Mac builds, so it needs its own verification.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-18i: Move the pinned Rust toolchain to 1.100 or newer, then drop the unfinished-build helpers [open]"]
```
