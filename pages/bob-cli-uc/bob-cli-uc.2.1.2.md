# Bead: bob-cli-uc.2.1.2 — Mount local-first Track Cards in Live Preview and Reading

[Bead Pages](../README.md) / [bob-cli-uc.2.1](bob-cli-uc.2.1.md) / bob-cli-uc.2.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-uc.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.2.md) · **Assignee:** `bob-cli-uc.2.1.2` · **Size:** medium
**Created:** 2026-12-04 06:24:11 EST · **Closed:** 2026-12-04 08:32:39 EST
**Plan:** [202612/track\_card\_ownership.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_card_ownership.md)

## Description

local-mounts: make report data optional, adopt the title slot in both views with a track recognizer and real source text, add the editor fallback widget, repair source-cache lifecycle and host defects, and extend the real harness with cold-cache and frontmatter ownership probes in both view orders.

## Notes

[2026-12-04T13:31:54Z · bob-cli-uc.2.1.2] Final real-Obsidian evidence on combined tree (bob-plugins 00a5cde + this phase's changes, main.js sha256 b0cfe721…): mounts PASS 41/41, baseline PASS 15/15, bob 0.6.0, xvfb + /snap/obsidian Electron. Screenshots: cold Reading (source held, native Properties visible), Reading after source (owned), Live-first turn with cold report, Reading->Live, forced slot fallback.

🔒 track-baseline-report.json
🔒 track-mounts-live-after-reading.png
🔒 track-mounts-live-first.png
🔒 track-mounts-reading-cold-source.png
🔒 track-mounts-reading-fallback.png
🔒 track-mounts-reading-first.png
🔒 track-mounts-report.json

[2026-12-04T13:32:20Z · bob-cli-uc.2.1.2] PROPOSED FOLLOW-UP: bob-plugins test "ranker cpu clock charges cpu work, not descheduling" (scripts/test-navigation-dependencies-stage-entry-and-view.cjs:629) failed once in npm test under host load avg ~16 (50 ms parked sleep charged 31.92 ms CPU, budget 16 ms); passed 3/3 alone on this tree and 2/2 on the clean base — already tracked by open task bob-cli-3w, corroborate there rather than filing new.

[2026-12-04T13:32:25Z · bob-cli-uc.2.1.2] PROPOSED FOLLOW-UP: Track pages in desktop Live Preview show the stored writer trailer `<!-- bob:track v1 sha256:… -->` as visible greyed text under the last record (see attached track-mounts-live-first.png; Reading hides it). Stored bytes must stay; a track-surface-scoped style for that trailer line likely belongs to the outer body-polish phase of bob-cli-uc, not header-ownership.

[2026-12-04T13:32:39Z · bob-cli-uc.2.1.2] local-mounts complete. Implementation landed earlier in bob-plugins 6f0b6426 (local-first model, report-as-patch, track title recognizer, editor fallback widget, trackCardEnsureSource + cache lifecycle, single cabinet stack, silent created kind, boot refresh hook, quote CSS removal, docs) and af7ac7c4 (harness startup). This run fixed the red real-Obsidian mounts acceptance: (1) the harness gated vault.read, which also stalls Obsidian's own MarkdownView load so no Reading card could paint — added a narrow plugin seam trackCardReadSource and gate that instead; (2) a Reading-first MarkdownView loads its hidden Live Preview editor, whose decorations remember the editor text as confirmed source, so the gate also withholds trackCardRememberSource for the path until Reading proves ownership from its own read; (3) trackUiProbe scanned the whole view container and read the hidden inactive-mode DOM — now scoped to the active mode (header-ownership should keep this scoping); (4) maskReport asserted the real rather than masked capabilities; (5) quote-title check scoped to pages with authored quotes; (6) Source-mode regex matched a literal backslash and counted hidden cards; (7) report records plugin commit/dirty/main.js sha256. Verified on combined tree (bob-plugins 00a5cde + changes, main.js sha256 b0cfe721…): real Obsidian mounts PASS 41/41 and baseline PASS 15/15 (bob 0.6.0, xvfb, snap Electron) — cold Reading keeps native Properties until source then owns, inline title hidden, one card/one stack, callout fail-open, report arrival keeps ownership in both orders, forced slot fallback shows Properties+Markdown, Source restores, disable/re-enable cleans and remounts, vault bytes unchanged; npm test exit 0 (11221 pass, 0 fail; perf 47/47); npm run docs:check passed (449 passed, 1 skipped); focused Track/ownership/e2e unit tests green; bob plugins sync deployed bob-ledger-tools (vault main.js identical to build) after the documented ff-merge recipe for 00a5cde. Reports and screenshots attached to this bead. No epic symbols.

## Attachments

- 🔒 track-baseline-report.json · application/json · 3.36523 KiB (private attachment)
- 🔒 track-mounts-live-after-reading.png · image/png · 1280×800 · 65.9102 KiB (private attachment)
- 🔒 track-mounts-live-first.png · image/png · 1280×800 · 59.1611 KiB (private attachment)
- 🔒 track-mounts-reading-cold-source.png · image/png · 1280×800 · 64.2783 KiB (private attachment)
- 🔒 track-mounts-reading-fallback.png · image/png · 1280×800 · 55.209 KiB (private attachment)
- 🔒 track-mounts-reading-first.png · image/png · 1280×800 · 64.8906 KiB (private attachment)
- 🔒 track-mounts-report.json · application/json · 16.1299 KiB (private attachment)

## Dependencies

- **Depends on:** [bob-cli-uc.2.1.1](bob-cli-uc.2.1.1.md) ✓ · ⧖ 2026-12-04
- **Blocks:** [bob-cli-uc.2.1.3](bob-cli-uc.2.1.3.md) ✓ · ⧖ 2026-12-04

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-uc.2.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uc.2.1.2/README.md) | [bob-cli-uc.2.1.2](bob-cli-uc.2.1.2.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@6f0b642`](https://github.com/bobs-org/bob-plugins/commit/6f0b64262a05419d38990d0dbd130257b60ce337) | feat(tracks): mount local-first Track Cards in previews | [bob-cli-uc.2.1.2](bob-cli-uc.2.1.2.md) | 2026-12-04 07:22:07 EST |
| bob-plugins | [`bob-plugins@af7ac7c`](https://github.com/bobs-org/bob-plugins/commit/af7ac7c4a0fd75dc167fb3a65db88b90cd9b3c36) | fix(e2e): harden Track mounts Obsidian harness startup and gating | [bob-cli-uc.2.1.2](bob-cli-uc.2.1.2.md) | 2026-12-04 07:44:30 EST |
| bob-plugins | [`bob-plugins@512e65b`](https://github.com/bobs-org/bob-plugins/commit/512e65b9a96c8b7fdc4b6a3814d306fb7d91f185) | fix(e2e): pass real-Obsidian Track mounts acceptance | [bob-cli-uc.2.1.2](bob-cli-uc.2.1.2.md) | 2026-12-04 08:33:25 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uc.2.1.2][1] | Check for notes from earlier attempts | 2 |
| read-by | [agent:bob-cli-uc.2.1.3][2] | Need prior phase notes for context | 1 |
| read-by | [agent:bob-cli-uc.2.1.land--1][3] | Verify child still closed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uc.2.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uc.2.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.2.1.land.md

<!-- sase:referenced-by:end -->
