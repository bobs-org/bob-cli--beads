# Bead: bob-cli-wa.7.1.2 — Ref Card Chapters cabinet and stored-callout fallback

[Bead Pages](../README.md) / [bob-cli-wa.7.1](bob-cli-wa.7.1.md) / bob-cli-wa.7.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wa.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.7.md) · **Assignee:** `bob-cli-wa.7.1.2` · **Size:** medium
**Created:** 2026-12-09 23:58:49 EST · **Closed:** 2026-12-10 01:32:26 EST
**Plan:** [202612/book\_chapter\_surfaces.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/book_chapter_surfaces.md)

## Description

cabinet: absorb the stored Chapters catalog into the first Ref Card cabinet, with a proportional spine, state labels, and fail-open rendering.

## Notes

[2026-12-10T06:31:54Z · bob-cli-wa.7.1.2] UI contract: Ref Card books identified by bob `book` mount a stored `[!chapters]` catalog as content cabinet rank 50 (Chapters = 1, Properties = 0). Closed header uses bob totals (`N of M read`, optional `K skipped`, `up next <title> · length`, remaining same-unit length of still-open chapters including current); never a percentage. Spine is proportional iff every chapter length is known, positive, and same-unit; otherwise equal segments with data-lengths=unavailable. Rings reuse the task-link painter (done disc, Next dot, blocked ⊖, skipped ⊘); cancelled displays as Skipped; unknown keeps its status_name. Empty catalogs mount with "No chapters" and never auto-open. Fail-open: duplicate/unmatched block ids when detail is ready, authored siblings, Source/mobile/embed/hover/print, body failure. Paint never spawns; subscribe on mount with requestOnSubscribe. Count-based `cabinets.ref.chapters` defaults use book.chapters.total. Stored catalog bytes are unchanged. Verification: npm test (11862 unit + 48 perf), npm run validate, npm run docs:check; bob plugins sync deployed bob-ledger-tools main.js/styles.css. No Obsidian screenshot pass (existing cabinets e2e keeps ref/attention.md properties-only); CSS fallback, forced-colors, and reduced-motion are unit-asserted.

[2026-12-10T06:32:09Z · bob-cli-wa.7.1.2] PROPOSED FOLLOW-UP: docs/cabinets.md kinds table still omits Chapters — this phase was forbidden from docs/memory edits; land or docs worker should add rank 50, numbering 1 vs Properties 0, header/spine/fail-open contracts.

[2026-12-10T06:32:15Z · bob-cli-wa.7.1.2] PROPOSED FOLLOW-UP: Obsidian cabinet/Ref Card screenshots of a synthetic book (light/dark, narrow/wide, forced-colors, reduced-motion, plugins-off) were not added to the existing ref/attention.md properties-only e2e; CSS fallback and media queries are unit-asserted instead.

[2026-12-10T06:32:26Z · bob-cli-wa.7.1.2] Chapters cabinet landed in bob-plugins: rank 50 content cabinet absorbs stored [!chapters] with proportional spine, state labels, fail-open matching, and paint-never-spawns. Verified npm test (11862 unit + 48 perf), npm run validate, npm run docs:check, and bob plugins sync of bob-ledger-tools. epic-symbols clean. Compact details become ladder rung 1 vs Properties 0 when the cabinet mounts.

## Dependencies

- **Depends on:** [bob-cli-wa.7.1.1](bob-cli-wa.7.1.1.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-wa.7.1.3](bob-cli-wa.7.1.3.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wa.7.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.7.1.2/README.md) | [bob-cli-wa.7.1.2](bob-cli-wa.7.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@72e83cb`](https://github.com/bobs-org/bob-plugins/commit/72e83cbe16ca69d6ec3fc60ce7edcf3e913e402b) | feat(cabinets): absorb stored chapters into the Ref Card | [bob-cli-wa.7.1.2](bob-cli-wa.7.1.2.md) | 2026-12-10 01:34:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wa.7.1.2][1] | Need remaining bead description, notes, design file, and DECISIONS | 10 |
| read-by | [agent:bob-cli-wa.7.1.3][2] | Need prior phase evidence | 1 |
| read-by | [agent:bob-cli-wa.7.1.land--1][3] | Review all closed child phases and their implementation/verification notes before integration closeout | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.7.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.7.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.7.1.land.md

<!-- sase:referenced-by:end -->
