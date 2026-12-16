# Bead: bob-cli-zt — bob prose diff -s silently ignores TO although docs say --stdin cannot be combined with it

[Bead Pages](../README.md) / bob-cli-zt

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-z0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.land/README.md) · **Size:** xsmall
**Created:** 2026-12-16 08:20:19 EST

## Description

\## Bug

- **Location:** `src/native/prose/cli.rs diff args (-s/--stdin vs TO); docs/prose.md`

Proposed by bob-cli-z0.10 (note #4), triaged by the bob-cli-z0 land agent. `bob prose diff NOTE v1 v2 -s < file` accepts TO and silently diffs against stdin instead, while docs/prose.md says --stdin 'cannot be combined with TO'. Fix with a clap conflicts_with like bob snapshots diff uses, plus a CLI test.

A user passing both gets a diff against stdin with no warning.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-zt: bob prose diff -s silently ignores TO although docs say --stdin cannot be combined with it [open]"]
```
