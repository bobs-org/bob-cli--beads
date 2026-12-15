# Bead: bob-cli-kz — legacy\_eat notebook keeps duplicate block IDs ^z-240410-7y and ^z-240410-7z inherited from the zorg-era eat.md

[Bead Pages](../README.md) / bob-cli-kz

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-k3.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-k3.land.md) · **Size:** small
**Created:** 2026-11-12 13:51:54 EST

## Description

\## Bug

- **Location:** `~/bob/legacy_eat.md lines 73 and 93`

Run `bob notebooks check` on the live vault (athena, 2026-11-12). It reports two errors in `legacy_eat.md`:

    73: [notebook_duplicate_block_id/error] duplicate block ID `^z-240410-7y` in this notebook
    93: [notebook_duplicate_block_id/error] duplicate block ID `^z-240410-7z` in this notebook

Proposed by bob-cli-k3.1, note #1 (the vault-cleanup phase of epic bob-cli-k3). That phase de-zorged `eat.md` into the `legacy_eat` notebook under `body`. The duplicates were already in the zorg-era `eat.md` history, and the migration preserved both historical restaurant rows on purpose. The epic did not introduce them. Fixing them needs Bryan's mapping: decide which row keeps each anchor, re-ID the other, and rewrite any inbound `[[legacy_eat#^z-240410-7y]]` / `-7z` links to the row they actually meant.


bob notebooks check reports 2 standing errors, and a link to either anchor resolves ambiguously.

## +1 Evidence

> **+1** by `bob-cli-ls.land` · 2026-11-15 22:51:12 EST
> **Observed since:** 2026-11-15 22:20:00 EST
>
> Independent report from bob-cli-ls.3 note #1 (PROPOSED FOLLOW-UP), triaged by the bob-cli-ls land agent: while retiring old_recur.md into the cash/legacy_recur notebook, bob-cli-ls.3 ran bob notebooks check and saw the same two duplicate block-ID errors in legacy_eat.md on the clean base tree. legacy_recur itself checks clean. bob-cli-ls did not touch legacy_eat.md, so this remains the pre-existing Zorg-era defect.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-kz: legacy_eat notebook keeps duplicate block IDs ^z-240410-7y and ^z-240410-7z inherited from the zorg-era eat.md [ready]"]
```
