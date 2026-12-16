# Bead: bob-cli-zw — Concurrent bob-plugins docs:check runs race on the shared bob-cli docs cache tree

[Bead Pages](../README.md) / bob-cli-zw

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-z0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.land/README.md) · **Size:** small
**Created:** 2026-12-16 08:20:45 EST

## Description

\## Flake report

- **Test:** `tools/docs/tests/test_compatibility.py::test_assemble_exposes_build_and_compatibility_flag`
- **Repro:** `npm run docs:check (bob-plugins), run concurrently from two workspaces`

Proposed by bob-cli-z0.14 (note #2), triaged by the bob-cli-z0 land agent. The 'documentation unit tests' stage of bob-plugins `npm run docs:check` failed once: bob-cli test_assemble_exposes_build_and_compatibility_flag raised shutil 'File exists' / 'No such file' errors under ~/.cache/bob-plugins-docs/bob-cli/target/docs. An unchanged rerun passed 449/449. Likely cause: concurrent docs checks from two workspaces share that one cache target/docs dir. Fix: give each run its own target dir, or lock it. This is related to, but not the same as, bob-cli-wx (the CARGO_TARGET_DIR inheritance of the same cache clone).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-zw: Concurrent bob-plugins docs:check runs race on the shared bob-cli docs cache tree [open]"]
```
