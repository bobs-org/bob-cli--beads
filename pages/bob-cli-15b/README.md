# Bead: bob-cli-15b — Let snipstop publish combine snippets added on two machines instead of holding on a rebase conflict

[Bead Pages](../README.md) / bob-cli-15b

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13o.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13o.land/README.md) · **Size:** medium
**Created:** 2026-12-23 15:31:56 EST

## Description

\## Feature proposal

When two machines each add a Snipstop snippet at the same alphabetical spot, the second `snipstop publish` should combine them by itself and push. Today it stops with `held` / `rebase_conflict`, because Git sees two neighbouring new lines as a text conflict. It undoes the rebase, and the snippet stays unpublished until someone rebases by hand. The receipt in Bob Mac Capture then offers only Retry, which cannot succeed.

`crates/snipstop-core/src/publish.rs` already has what this needs. `CatalogChange::between` finds which entries the waiting commits changed, and `preview_upsert_text` / `preview_delete_text` replay entries onto a catalog text. On a conflict, when every waiting commit holds only the catalog, replay those entries onto the remote's catalog and commit the result. Keep holding when both sides changed the same trigger to different text, when a replay is not exact, or when the merged catalog does not load.

Reproduced by bob-cli-13o.2 (note 2) on a throwaway copy of the dotfiles: `zqz` added on one clone and `zzfar` on the other. The code still behaves this way at snipstop d9871b0: `rebase()` maps every failed `git rebase` to `RebaseConflict`.


Epic bob-cli-13o planned the hold on purpose: "Any conflict runs `git rebase --abort` and holds." Its publish command does that safely, and the snippet still works on the machine that saved it. Merging snippets by meaning is a new ability with its own rules for real conflicts, in the snipstop repo.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-15b: Let snipstop publish combine snippets added on two machines instead of holding on a rebase conflict [open]"]
```
