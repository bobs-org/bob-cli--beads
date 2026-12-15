# Bead: bob-cli-ub — Upgrade the vault's Dataview past 0.5.68 if a release honors excludedFolders

[Bead Pages](../README.md) / bob-cli-ub

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.land.md) · **Size:** medium
**Created:** 2026-12-04 03:50:49 EST

## Description

\## Feature proposal

Check whether a Dataview release newer than the vault's 0.5.68 honors `excludedFolders` (or otherwise skips Obsidian's user-ignored paths), and if one does, upgrade the vault's Dataview so it stops indexing old_lib/, _generated/, done/, ref_history/, and _meta/migration/.

Evidence: proposed by bob-cli-s9.4 note #2 and repeated by bob-cli-s9.18 note #11. The bundled 0.5.68 main.js has no `excludedFolders` in DEFAULT_SETTINGS, never reads that key, and indexes through `Vault.getMarkdownFiles()` without `isUserIgnored`. The s9.4 vault-config phase already wrote `excludedFolders` into `.obsidian/plugins/dataview/data.json` and `userIgnoreFilters` into app.json, so Search, Graph, quick switcher, and the metadata cache skip those trees while Dataview still walks them. Two related vault decisions are Bryan's alone and were reported by s9.4 and s9.18, so leave them alone here: keep or undo the Excluded-files list, and split or quarantine the 738,296-byte mail/2025/250625_external_missed_appointment.md. Keep `prettyRenderInlineFieldsInLivePreview` true (dataview_pills = restore). Confirm the upgrade survives Mac Obsidian (git log -p on the plugin folder after the next sync).


Upgrading a third-party community plugin in the vault was outside every bob-cli-s9 phase; the vault-config phase only changed settings. Whether any newer Dataview release honors the setting is unverified, so this starts as a check.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ub: Upgrade the vault's Dataview past 0.5.68 if a release honors excludedFolders [ready]"]
```
