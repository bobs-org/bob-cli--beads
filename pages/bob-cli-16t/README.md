# Bead: bob-cli-16t — Old bead IDs stop resolving from other projects after a prefix change, even with the old name as an alias

[Bead Pages](../README.md) / bob-cli-16t

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15w--3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15w.md) · **Size:** medium
**Created:** 2026-12-25 09:07:43 EST

## Description

A bare old bead ID stops resolving from other projects once a project's bead prefix changes, even when the old name is kept as a project alias.

Root cause: `bead_probe_target_owner` (`sase_core/crates/sase_core/src/bead/target_probe.rs`) returns `miss` when the ID's prefix differs from the store's configured `issue_prefix`. It does this before it looks for the ID's event stream, which still exists. The Python router (`_route_full_id_target` in `src/sase/bead/cross_project.py`) already gives each store its `project_refs`, which include aliases, but uses them only for stores that are unavailable. An alias therefore never helps a healthy store.

Measured on 2026-12-25 with sase e9cca3415a: in a copy of the store, changing `issue_prefix` back to the old value turned the same lookups from `miss` into `hit`.

What still works: reading the old ID inside the renamed project, and `sase bead read <old-id> -P <project-or-alias>` from anywhere.

Wanted: a full ID resolves when its stream exists in an enabled project's store and its prefix is that project's configured prefix, name or alias. One option is to pass the accepted prefixes to the probe. Keep the cheap prefix rejection for unrelated stores and the current ambiguity error when two stores match.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/bead/target_probe.rs (prefix check); src/sase/bead/cross_project.py _route_full_id_target`

1. In a project whose store holds beads named `old-*`, change `issue_prefix` to `new` and give the project the alias `old`.
2. From another project run `sase bead read old-1 -r "test"`. It prints `Error: issue not found: old-1`.
3. Run `sase bead read old-1 -P old -r "test"`. It prints the bead.


Anyone reading or acting on an old bead ID from another project gets 'issue not found' after a rename. No data is lost.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-16t: Old bead IDs stop resolving from other projects after a prefix change, even with the old name as an alias [open]"]
```
