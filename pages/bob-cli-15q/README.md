# Bead: bob-cli-15q — bob nightly exits 1 when another machine pushes the vault during its task archive step

[Bead Pages](../README.md) / bob-cli-15q

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15g.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.land/README.md) · **Size:** small
**Created:** 2026-12-24 07:54:34 EST

## Description

Proposed by `bob-cli-15g.1.9` (note #2) and confirmed in athena's log by the
`bob-cli-15g.1` land agent. It is older than that epic and has nothing to do with Keep.

`bob nightly` runs `bob task archive` as step 2 and `bob vault-sync` last. The archive
pushes on its own. When another machine pushed since the last sync, Git rejects that push
("fetch first") and the step fails, so the whole run exits 1. The last step then merges
and pushes, so nothing is lost, but cron reports a failure that needs no action.

Two ways to fix it:

- Under `bob nightly`, leave the push to the vault-sync step at the end.
- After a rejected push, let vault-sync's own fetch, merge and push finish the job.

A plain `git pull` in the archive would skip vault-sync's block merge, so avoid that.

---

\## Bug

- **Location:** `src/native/collect_done/git.rs:249`

Push a commit to the vault's remote from another machine, then run bob nightly on athena before it syncs. Step 2/10 ends with '! [rejected] master -> master (fetch first)' and 'bob task archive: git push failed with exit code 1'. See ~/.local/state/cron/bob-nightly.log on athena for 2026-12-23 and 2026-12-24.

cron reports a failed night although the last step pushed everything.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-15q: bob nightly exits 1 when another machine pushes the vault during its task archive step [open]"]
```
