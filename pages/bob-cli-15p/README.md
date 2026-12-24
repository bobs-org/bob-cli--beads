# Bead: bob-cli-15p — vault-sync stops for good when two machines rename one note differently

[Bead Pages](../README.md) / bob-cli-15p

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15g.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.land/README.md) · **Size:** medium
**Created:** 2026-12-24 07:54:24 EST

## Description

Proposed by `bob-cli-15g.1.8` (note #1), which reproduced it with two scratch clones. The
`bob-cli-15g.1` land agent confirmed the missing case in source at f354f4a1e. It is older
than that epic, which fixed the same case only for Keep import records.

When two machines rename one note differently, Git reports the old name as `DD` (both
deleted) and the two new names as `AU` and `UA`. `settle` in
`src/native/vault_sync/merge.rs` handles `UU`, `AA`, `UD`, `AU`, `DU` and `UA`, so `DD`
falls through to `unhandled conflict`. Every later run stops the same way until somebody
merges by hand, and nothing syncs meanwhile.

Accepting `DD` as "the old name goes" is not enough. For a rename on both sides Git also
writes its merged text, conflict markers included, under both new names. The fix has to
read each side's note from its own commit, as `merge_import_records` now does for Keep
records. Then decide whether both new names stay or the pair is reported as a conflict,
and add a case to `tests/cli/vault_merge.rs`.

---

\## Bug

- **Location:** `src/native/vault_sync/merge.rs settle`

In two scratch clones of one vault, commit a rename of old.md to mine.md in the first and to theirs.md in the second. Push one and run bob vault-sync in the other. It ends with 'conflict_state: unhandled conflict DD at old.md', exit 1, on every run.

Sync on that machine stays stopped, for every note, until the merge is finished by hand.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-15p: vault-sync stops for good when two machines rename one note differently [open]"]
```
