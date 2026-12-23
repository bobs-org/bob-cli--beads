# Bead: bob-cli-148 — bob task split --section never splits: it only lists the candidates and exits 2

[Bead Pages](../README.md) / bob-cli-148

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-13p.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.land/README.md) · **Size:** small
**Created:** 2026-12-23 04:19:56 EST

## Description

Proposed by `bob-cli-13p.3` (note #1), confirmed in the code by the `bob-cli-13p` land agent.

`docs/task-split.md` says `-s, --section TITLE` will "split that section's bullets". It never
splits anything: it always lists the candidates and exits 2.

Root cause: `run` in `src/native/task_split/command.rs` builds `SplitSelection::Section`, then
returns `list_candidates` unless `--match`, `--nth` or `--bullet-ref` was given. Clap declares
all three as conflicting with `--section`, so no command line gets past that check.

Either treat `--section` as a selection, or allow it together with the other three as a scope,
and make the help and the docs say which. It predates epic `bob-cli-13p`.

---

\## Bug

- **Location:** `src/native/task_split/command.rs (run)`

Run `bob task split NOTE --section TITLE` on a note whose section has bullets. It prints the candidate list and exits 2, with or without --dry-run.

A documented option does nothing.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-148: bob task split --section never splits: it only lists the candidates and exits 2 [open]"]
```
