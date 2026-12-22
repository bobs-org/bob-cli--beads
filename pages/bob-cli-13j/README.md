# Bead: bob-cli-13j — Split the bob\_cli crate so CI and the Mac can compile it in parts

[Bead Pages](../README.md) / bob-cli-13j

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-125.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-125.1.land/README.md) · **Size:** xlarge
**Created:** 2026-12-22 14:11:50 EST

## Description

Called for by the "Not in this epic" section of plan:202612/shorter_ci_waits.md: file this if compiling still dominates the macOS jobs after the CI split. It does.

`src/` is one crate, `bob_cli`, of about 1.3 million lines, and every CI job compiles it at least once.

**Measured 2026-12-22, no build cache**
- macOS `unit`, run 50998181140, 32m34s: Clippy 12m09s, `bob` build 5m40s, library test build 11m37s, and tests 2m12s. Compiling is about 90% of the job.
- macOS `integration`, run 50988797328, 27m01s: the cli build alone is 7m33s.
- Peak compiler memory: about 8 GB for the library and 11 to 12 GB for its test build. The Linux runner has 16 GB. The macOS runner has 7 GB and swaps.
- The longest single macOS compile was Clippy at 14m31s.

**What it would change**
- CI could cache and rebuild parts, and the `tools/ci/lanes.py` rule that keeps the two big compiles apart would matter less.
- decisions:mac-bob-comes-from-ci-builds names a split that compiles comfortably in 8 GB as a reason to reopen it.

Start by measuring which modules can leave the crate first and what depends on them. Keep the published package, `bob-obsidian`, and its size limits working.

---

\## Feature proposal

Split the 1.3-million-line bob_cli crate into workspace crates that compile and cache separately.

The CI epic changed how the crate is tested, not how it is built. Its plan names this as a separate project.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-13j: Split the bob_cli crate so CI and the Mac can compile it in parts [open]"]
```
