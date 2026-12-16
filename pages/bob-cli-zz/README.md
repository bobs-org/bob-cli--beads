# Bead: bob-cli-zz — Prose and snapshot diffs mark a section renamed when its title did not change

[Bead Pages](../README.md) / bob-cli-zz

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-z0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.land/README.md) · **Size:** small
**Created:** 2026-12-16 08:21:11 EST

## Description

\## Bug

- **Location:** `src/native/prose/diff.rs pair_diff / similarity pairing (Pair::Match renamed: true); bob-plugins 241trb snapshotVersionSections normalization`

Proposed by bob-cli-z0.15 (note #3), triaged by the bob-cli-z0 land agent. When key matching leaves sections unpaired (for example duplicate titles), the similarity pass pairs them with renamed: true, and pair_diff then reports state renamed with from_title equal to title. Seen in `bob snapshots diff -f json` (prose and words engines) and shared with `bob prose diff`. Fix: report changed/moved/unchanged when the titles match, update goldens deliberately, then drop the plugin's normalization in snapshotVersionSections (241trb).

Diff JSON and human output call an edited section 'renamed'; the plugin currently papers over it.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-zz: Prose and snapshot diffs mark a section renamed when its title did not change [open]"]
```
