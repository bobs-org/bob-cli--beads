# Bead: bob-cli-zs — Prose diff prints empty ~~~~ / \*\*\*\* markers for whitespace-only insert and delete runs

[Bead Pages](../README.md) / bob-cli-zs

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-z0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.land/README.md) · **Size:** small
**Created:** 2026-12-16 08:20:10 EST

## Description

\## Bug

- **Location:** `src/native/prose/diff.rs render_runs (shared by bob prose diff and bob snapshots diff)`

Proposed by bob-cli-z0.10 (note #3), triaged by the bob-cli-z0 land agent. Diff a prose note whose only change is a trailing newline (or other whitespace-only run): the human output prints `here.~~~~****`, empty strike and insert markers around nothing. Skip runs whose text is whitespace-only when rendering markers. Update the bob prose diff goldens deliberately.

Noise in bob prose diff and bob snapshots diff human output; JSON unaffected.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-zs: Prose diff prints empty ~~~~ / **** markers for whitespace-only insert and delete runs [open]"]
```
