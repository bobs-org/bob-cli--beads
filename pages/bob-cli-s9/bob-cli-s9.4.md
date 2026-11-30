# Bead: bob-cli-s9.4 — Audit and apply Obsidian indexer settings in the vault

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.4` · **Size:** medium
**Created:** 2026-11-30 10:22:03 EST · **Closed:** 2026-11-30 10:37:23 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

vault-config: audit, then apply cold-tree exclusions and third-party indexer settings in the vault's tracked .obsidian config (Excluded files, Dataview, Tasks, Metadata Menu, Linter, community and core plugins), remove the stale bob-copy-chips enablement, and report the monster notes for Bryan to decide on.

## Notes

[2026-11-30T15:36:59Z · bob-cli-s9.4] Applied vault-config on athena. Obsidian was not running. bob vault-sync first was clean; commit d73fd76ca9aca2bfd6b4f820d34fbc5dcf89d8b4 chore(obsidian): trim indexer work (7 files) is on origin/master via merge b8ad007965f72f6d4875d275c4e9c6bda3b4e8d0. Local bob-copy-chips plugin folder removed (gitignored); Mac folder remains until plugins-retire or Bryan deletes it.

AUDIT (7087 md notes)
- Cold trees: old_lib/ 0 md + 698 PDFs; _generated/ 1131 md (0 #task); _meta/migration/ 11 md; done/ 57 md (4067 #task, 67% of vault tasks); ref_history/ 1 md; _conflicts/ 9 md (311 #task copies).
- Wikilinks from live notes into cold trees: done/ 2771 (archive task-block links), _meta/migration/ 14 (from _meta/Bob Home.md), _generated/ 7 (from Bob Home), ref_history/ 1, old_lib/ 0. Embeds into done/ 571. Excluded files stay linkable.
- Dataview: 0 `dataview` fences; 2 live `dataviewjs` fences (dash.md uses Tasks getTasks + bob-ledger-tools; rotten.md uses bob-ledger-tools freshness API). Neither reads cold trees. enableDataviewJs left true. Inline Dataview already off.
- Skip semantics (bundled main.js + Obsidian  asar): userIgnoreFilters compile to ^prefix regexes (or /regex/); metadataCache.isUserIgnored skips Search, Graph, quick switcher, tags, properties, backlinks indexing. Vault.getMarkdownFiles() does NOT filter them. Dataview 0.5.68 DEFAULT_SETTINGS has no excludedFolders and never reads that key; it indexes via getMarkdownFiles(). Metadata Menu filters with path.startsWith(fileIndexingExcludedFolders) (UI stores trailing slashes). Tasks globalQuery is a result filter only; the plugin still indexes every markdown file; bob's native engine honors globalQuery (never add done/).
- Metadata Menu: no fileClass frontmatter, classFilesPath null, fileClassQueries []. Only a type File preset (dv.pages parent=type.md). No Bob plugin uses it. Removed from community-plugins.json; data.json left cheap for re-enable.
- Linter: only enabled rule add-blank-line-after-yaml; lintOnSave was true.
- Core plugins: publish true with no publish.json and no publish files (disabled). Canvas kept: Untitled.canvas exists (2 bytes). bases kept: 13 .base files. daily-notes.json and templates.json present.
- Search of done/: workspace.json does not mention done/. Bryan links into done/ heavily; he does not appear to search it. done/ included in userIgnoreFilters.
- Tasks in _templates/: 3 template lines (new_project.md, daily.md). old_lib holds no tasks so omitted from globalQuery. lib/ has 202 md + 21 live annotation tasks — not excluded.
- Monster notes >300KB: (1) mail/2025/250625_external_missed_appointment.md 738296 bytes, owner bob-gmail — suggest split/quarantine; bob may regenerate mail notes, do not move without Bryan. (2) _generated/queries/zoq/all_read.md 455986 bytes, owner import/generated — already under userIgnoreFilters; suggest stop generating this snapshot or leave it excluded. Near-threshold now excluded via done/: done/gtd_daily_done.md 253549, done/bob_done.md 238203.

JSON KEYS CHANGED (acceptance: confirm Mac Obsidian did not write these back)
- app.json: added userIgnoreFilters = [old_lib/, _generated/, _meta/migration/, done/, ref_history/, _conflicts/]
- community-plugins.json: removed bob-copy-chips, metadata-menu
- core-plugins.json: publish true -> false
- plugins/dataview/data.json: refreshInterval 2500 -> 30000; prettyRenderInlineFieldsInLivePreview true -> false; excludedFolders extended (enableDataviewJs stays true)
- plugins/obsidian-tasks-plugin/data.json: autoSuggestMinMatch 0 -> 2; globalQuery += path does not include _generated and _templates (done/ not added)
- plugins/metadata-menu/data.json: fileIndexingExcludedFolders set (trailing slashes); isAutoCalculationEnabled, enableFileExplorer, enableBacklinks, enableSearch, enableProperties -> false
- plugins/obsidian-linter/data.json: lintOnSave true -> false

Indexer surface leaving Obsidian metadata cache: ~698 PDFs in old_lib, 1131 _generated notes, 57 done notes (4067 archived tasks), 11 migration notes, 1 ref_history, 9 conflict copies. Dataview 0.5.68 still walks getMarkdownFiles() until upgraded.

[2026-11-30T15:37:08Z · bob-cli-s9.4] PROPOSED FOLLOW-UP: Upgrade Dataview past 0.5.68 so excludedFolders is honored — bundled main.js has no excludedFolders and indexes via getMarkdownFiles() without isUserIgnored, so Dataview still walks old_lib/_generated/done/ref_history/_meta/migration until then; userIgnoreFilters already drop those from Search/Graph/quick switcher/metadata cache.

[2026-11-30T15:37:23Z · bob-cli-s9.4] Verified on athena: Obsidian not running; audit recorded; applied userIgnoreFilters, Dataview refresh/prettyLP/excludedFolders, Tasks minMatch+globalQuery (_generated/_templates, not done/), Metadata Menu overlays off + indexing exclusions and removed from community-plugins, Linter lintOnSave false, removed bob-copy-chips, disabled unused Publish; enableDataviewJs kept true (dash.md, rotten.md); canvas kept (Untitled.canvas). Commit d73fd76ca9aca2bfd6b4f820d34fbc5dcf89d8b4 chore(obsidian): trim indexer work on origin/master via b8ad00796. JSON keys listed on the bead for acceptance. No epic-symbols leftovers.

## Dependencies

- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ◐ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.4/README.md) | [bob-cli-s9.4](bob-cli-s9.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:gm][1] | Check phase decisions and scope for breaking-change review | 1 |
| read-by | [agent:gm.f0][2] | Follow-up risk review: check landed-phase notes and follow-ups for breakage risk | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm.f0/README.md

<!-- sase:referenced-by:end -->
