# Bead: bob-cli-y7.4 — Album link on Outline and the album's way back (bob-plugins)

[Bead Pages](../README.md) / [bob-cli-y7](README.md) / bob-cli-y7.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6q.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6q.plan.md) · **Assignee:** `bob-cli-y7.4` · **Size:** small
**Created:** 2026-12-14 20:28:12 EST · **Closed:** 2026-12-14 20:57:41 EST
**Plan:** [202612/merge\_beats\_outline.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/merge_beats_outline.md)

## Description

album-links: a Ctrl+L-hintable album link in the Outline cabinet header trail, a linked album title in the Beats sheet header, and an Album Card prose strip linking back to the post, all from existing prose_albums_v1 data.

## Notes

[2026-12-15T01:57:18Z · bob-cli-y7.4] PROPOSED FOLLOW-UP: corroborates bob-cli-vi (already tracked, no new bead needed) — scripts/test-ledger-tools-nav-groups-tree-performance.cjs "tree index builds 8,000 files within 30 ms best-of-5 CPU" failed once in npm test at 31.00 ms CPU under load 24/21/15 on 64 cpus, then passed 3/3 alone; the album-links change does not touch the nav-groups tree.

[2026-12-15T01:57:28Z · bob-cli-y7.4] HANDOFF for merged-outline (bob-cli-y7.5) and align-sheet (bob-cli-y7.6): the shared links live in plugins/bob-ledger-tools/src/241tlb-plugin-prose-album-links.js. proseNoteCardOpenOptions() passes options.album ({path,title} from proseAlbumLinkModel(plan)) plus onOpenAlbum/onHoverAlbum; proseNoteCardBuildEl() puts proseNoteCardAlbumLinkEl() in the Outline head trail via propertyCardBuildFoldRow extras, so a merged Outline header should keep passing it as an extra, with the ⇄ Align N chip after it. The card signature includes options.album. The Album Card strip is div[data-album-prose-strip] (proseAlbumStripEl, appended in albumHeaderBuildEl just before albumSchemaHeaderAppend); align-sheet can append its Align action to that div. The Beats sheet header link closes the sheet via BeatsSheetModal.beatsOpenAlbum(). Link CSS: .bob-album-link / .bob-album-link-label in styles.css (link never clips, label truncates, so Ctrl+L badges stay visible).

[2026-12-15T01:57:41Z · bob-cli-y7.4] album-links done in bob-plugins (bob-ledger-tools): Outline head trail link "📇 <album>" (a.internal-link, visible while closed; click/Enter opens the album without toggling Outline; Mod-click/middle-click opens a new tab; hover previews), Beats sheet header album title as the same link (closes the sheet, then opens the album), and Album Card prose strip "📝 Feeds <post> · N/M placed" above Schema linking back (⚠ held for held bindings). All from cached prose_albums_v1 data; no bob spawns. Verified: new scripts/test-ledger-tools-album-links.cjs 18/18; full npm test 12178 unit pass and 47/48 perf (the miss is the known load flake tracked by bob-cli-vi, 3/3 alone); build:check and docs:check pass; obsidian-beats-e2e extended and 63/63 against a debug bob from clean bob-cli master 54f310a: the link is found under Jump to link scan roots, a badge inside it stays visible, and a hint-style click plus a real CDP pointer click open the album in the same leaf with Outline unchanged, in Live Preview and Reading view, plus the strip and sheet links. One-off run with the real mrj-jump-to-link 0.6.2 plugin in a scratch vault: the Outline link (J) and the strip link (K/J) are hinted and followed in both modes. Docs: prose-card.md, beats-sheet.md, albums.md. Deployed with bob plugins sync (the two refused plugins were clean-synced per docs/develop/deployment.md after fast-forwarding to landed 2c8f088; no -F).

## Dependencies

- **Blocks:** [bob-cli-y7.5](bob-cli-y7.5.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y7.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.4/README.md) | [bob-cli-y7.4](bob-cli-y7.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@875e7bc`](https://github.com/bobs-org/bob-plugins/commit/875e7bcc57d9e793c80cff576c50685463ac59a0) | feat(prose): link a bound post and its album from both ends | [bob-cli-y7.4](bob-cli-y7.4.md) | 2026-12-14 20:58:28 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y7.4][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-y7.5][2] | Check sibling phases' notes and whether align-sheet is concurrently editing the same fragments | 1 |
| read-by | [agent:bob-cli-y7.6][3] | Need sibling phases' close notes to learn what landed and what align-sheet builds on | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.6/README.md

<!-- sase:referenced-by:end -->
