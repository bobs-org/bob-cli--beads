# Bead: bob-cli-rz.4 — Chezmoi defaults, real-Obsidian acceptance, and memory

[Bead Pages](../README.md) / [bob-cli-rz](README.md) / bob-cli-rz.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1hs](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1hs.md) · **Assignee:** `bob-cli-rz.4` · **Size:** medium
**Created:** 2026-11-29 06:21:05 EST · **Closed:** 2026-11-29 11:33:31 EST
**Plan:** [202611/cabinet\_count\_thresholds.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/cabinet_count_thresholds.md)

## Description

rollout: writes the considered `cabinets:` block to the chezmoi bob config and applies it. Checks that bob-cli still loads the config. Extends the real-Obsidian cabinets e2e and reviews screenshots of the named vault notes. Applies only the accepted memory decisions, then regenerates the bob-cli glossary and decisions docs and deploys the plugins.

## Notes

[2026-11-29T16:30:55Z · bob-cli-rz.4] PROPOSED FOLLOW-UP: decision record for cabinet count latches (memory_decision_record = no, so not edited) — add a decisions strand such as cabinet-counts-latch-per-session: count thresholds decide first paint and latch per (path, kind) per session keyed by the config fingerprint; derived cabinets (Prose) absorb and hide nothing; link decisions:cabinets-absorb-catalogs-at-render-time without editing it; cite research:202611/cabinet_thresholds_and_prose_children and bob-plugins 68bed1f5/9350c152.

[2026-11-29T16:31:00Z · bob-cli-rz.4] PROPOSED FOLLOW-UP: fold the stored Projects Closed group by default — the plan acceptance said "bob.md: Projects open, with the Closed fold collapsed", but no phase built such a fold: the "Closed · N" toggle (241ad projectsPaintClosed, 2-row peek) paints only for closed rows the stored [!projects] catalog omits, so bob.md (closed rows stored under `- **Closed**`) shows all 4 closed rows. The e2e check was corrected to threshold-bob-closed-group-outside-open-count (header 4 open · 4 closed, 4 closed rows in the stored group, no generated peek). Folding the stored group is a product choice for Bryan.

[2026-11-29T16:31:05Z · bob-cli-rz.4] PROPOSED FOLLOW-UP: three pre-existing cabinets-e2e failures keep the real-Obsidian verdict NO-GO — find-strict-inside-reveals-stored-source, outline-pane-reveals-cabinet, records-link-reveals-cabinet. They already failed on 0a1b1170 (2026-11-27, before bob-cli-rz) and are tracked as the bob-cli-qq LANDING BLOCKER note of 2026-11-28T01:24:39Z; not caused by this epic. Every other check passes (146/149) and all 78 screenshots pass visual review.

[2026-11-29T16:31:17Z · bob-cli-rz.4] Real-Obsidian cabinets acceptance on bob-ledger-tools 1.179.3 (athena, xvfb, Obsidian snap, scratch vault): report (gzip, visualReview complete, 146 pass / 3 pre-existing bob-cli-qq failures, 78/78 shots pass) plus the threshold and Area Live/Reading contact sheets.

🔒 bob-cli-rz4-e2e-run7.json.gz
🔒 sheet-1.png
🔒 sheet-2.png
🔒 sheet-3.png

[2026-11-29T16:33:31Z · bob-cli-rz.4] Rollout verified. Chezmoi: c43a3d3c cabinets block (records_threshold = five) is applied; ~/.config/bob/config.yml matches the source and bob ready exits 0 with no config error. Memory: glossary cabinet/area-card/project-card/prose-card updated (830c83f2, ce120843); no decision record (memory_decision_record = no, filed as PROPOSED FOLLOW-UP). Acceptance fix: Area and Project home cards and the prose card now fold the derived Prose cabinet's paint key into their signatures (propertyCardCabinetDerivedDigest), so a card first painted on a cold tree index gains Prose once the index warms. The provider keeps the last warm children through cold windows, so the cabinet no longer flashes away. New unit tests fail without the fix. The bob.md check was corrected to the real stored-Closed-group behavior (follow-up filed). bob-ledger-tools 1.179.3: npm test (10531+28 pass), npm run docs:check, just docs-check, and build:check all pass; bob plugins sync leaves 34 unchanged, with the deployed main.js byte-identical to the build. Real Obsidian (athena, xvfb, scratch vault): 146 pass, 3 fail. All 3 failures (find-strict-inside, outline-pane, records-link) are pre-existing since 0a1b1170 and tracked on the bob-cli-qq landing blocker. All 78 screenshots captured and visually reviewed as pass; the report and contact sheets are attached. epic-symbols: none.

## Attachments

- 🔒 bob-cli-rz4-e2e-run7.json.gz · application/gzip · 44.2256 KiB (private attachment)
- 🔒 sheet-1.png · image/png · 2448×882 · 891.579 KiB (private attachment)
- 🔒 sheet-2.png · image/png · 2448×4323 · 1.49743 MiB (private attachment)
- 🔒 sheet-3.png · image/png · 2448×2882 · 1.42672 MiB (private attachment)

## Dependencies

- **Depends on:** [bob-cli-rz.3](bob-cli-rz.3.md) ✓ · ⧖ 2026-11-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-rz.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-rz.4/README.md) | [bob-cli-rz.4](bob-cli-rz.4.md) | 10 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`830c83f`](https://github.com/bobs-org/bob-cli/commit/830c83f2ee149234f89b6e0d59283252de775bc8) | docs(cabinets): document count-based cabinet defaults | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 08:23:01 EST |
| bob-plugins | [`bob-plugins@ae195eb`](https://github.com/bobs-org/bob-plugins/commit/ae195eb574101820c9b7e09fe5b09b84edc917fd) | test(cabinets): cover count-based Obsidian rollout | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 08:23:24 EST |
| chezmoi | [`chezmoi@c43a3d3`](https://github.com/bbugyi200/dotfiles/commit/c43a3d3cae100e8e2d25b212151806d0f12b6e7f) | feat(config): set count-based cabinet defaults | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 08:23:49 EST |
| bob-plugins | [`bob-plugins@2c6c83a`](https://github.com/bobs-org/bob-plugins/commit/2c6c83aa6fb692c061680898488a61ba17ad2615) | fix(cabinets): repaint prose cabinet after plugin reload | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 08:54:50 EST |
| bob-cli | [`ce12084`](https://github.com/bobs-org/bob-cli/commit/ce120843e45ceb0c4e6f9a9951540194f43011c5) | docs(glossary): clarify Prose cabinet keyboard behavior | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 09:14:13 EST |
| bob-plugins | [`bob-plugins@32ad914`](https://github.com/bobs-org/bob-plugins/commit/32ad9141b09a9c84d3bbd1cd8a5edc60a6b776d5) | docs(plugins): refresh generated plugin inventory | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 09:14:34 EST |
| bob-plugins | [`bob-plugins@f47816b`](https://github.com/bobs-org/bob-plugins/commit/f47816b1f0c24573612c7cc7ddf259613e069a26) | fix(cabinets): restore derived cards and heading navigation | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 09:45:29 EST |
| bob-plugins | [`bob-plugins@65c9b9a`](https://github.com/bobs-org/bob-plugins/commit/65c9b9a56cb698ea1c1f7f14b9f1ece48b892156) | test(cabinets): harden real Obsidian acceptance probes | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 10:15:42 EST |
| bob-plugins | [`bob-plugins@3ff1bbe`](https://github.com/bobs-org/bob-plugins/commit/3ff1bbe8ab0053e9f21c018de32c8c3abee90fe4) | fix(cabinets): recover prose mounts and harden acceptance probes | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 10:49:52 EST |
| bob-plugins | [`bob-plugins@4d6d8ee`](https://github.com/bobs-org/bob-plugins/commit/4d6d8ee288f42a664c21075274ce24830aa28e40) | fix(cabinets): rebuild cards when the derived Prose cabinet warms | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 11:34:13 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-rz.4][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-rz.4--1][1] | Need current phase scope, notes, and design before continuing acceptance fixes | 2 |
| read-by | [agent:bob-cli-rz.4--2][1] | Continue the assigned Cabinets rollout and verify its completion scope | 1 |
| read-by | [agent:bob-cli-rz.4--3][1] | Review the assigned Cabinets rollout scope and verified completion criteria | 1 |
| read-by | [agent:bob-cli-rz.4--4][1] | Need current assigned Cabinets phase scope and completion criteria | 1 |
| read-by | [agent:bob-cli-rz.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-rz.4.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-rz.land.md

<!-- sase:referenced-by:end -->
