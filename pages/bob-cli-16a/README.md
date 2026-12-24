# Bead: bob-cli-16a — A commit through sase added an empty bead store (sdd/beads) to bob-mac-capture

[Bead Pages](../README.md) / bob-cli-16a

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-152.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.land/README.md) · **Size:** large
**Created:** 2026-12-24 16:49:16 EST

## Description

Proposed by bob-cli-152.1.7 (note #6), checked by the bob-cli-152.1 land agent. bob-mac-capture f9bdd1e21 is the only commit that touches `sdd/`. It adds `beads.db` and `issues.jsonl`, both empty, and a default `config.json`. The phase worker found that the files appeared after its turn ended and just before the commit step, and were not among its submitted paths.

Likely source, not proven: `get_project()` in sase `src/sase/bead/cli_common.py` calls `init_beads` when it finds no store, so bead code that runs with a linked repo as its working directory creates one.

Two parts, in this order: stop sase from creating the store there, then delete `sdd/` from bob-mac-capture. Deleting it first may not last, because that commit goes through the same step. Without `sdd/` the tree is fa23cd11, which passed macOS run 51618929188.

---

\## Bug

- **Location:** `sase src/sase/bead/cli_common.py get_project; bob-mac-capture sdd/beads`

In bob-mac-capture run `git log --stat -- sdd`. The exact call that creates the store has not been reproduced.

`sase bead list` in bob-mac-capture answers `No issues found` instead of using the project's store. The app, its build, and its tests are not affected.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-16a: A commit through sase added an empty bead store (sdd/beads) to bob-mac-capture [open]"]
```
