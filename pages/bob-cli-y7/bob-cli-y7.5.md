# Bead: bob-cli-y7.5 — Merged Outline cabinet (bob-plugins)

[Bead Pages](../README.md) / [bob-cli-y7](README.md) / bob-cli-y7.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6q.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6q.plan.md) · **Assignee:** `bob-cli-y7.5` · **Size:** medium
**Created:** 2026-12-14 20:28:13 EST · **Closed:** 2026-12-14 23:23:20 EST
**Plan:** [202612/merge\_beats\_outline.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/merge_beats_outline.md)

## Description

merged-outline: capability-gated Outline that paints headings, coverage states, and per-row beats in document order, keeps today's layout as the fallback, and retires the Beats cabinet on capable hosts with its config key kept as an alias.

## Notes

[2026-12-15T04:22:52Z · bob-cli-y7.5] PROPOSED FOLLOW-UP: bob prose align treats an in-body H1 as an add-able section — in a scratch vault, a prose note whose body opens with `# Title` got that H1 listed in unmatched_headings with action "add" and align.order_drift=true; decide whether H1 (the page title) should be excluded from the align plan, as Bob Prose numbering treats it, before the merged Outline shows it as "not in album".

[2026-12-15T04:22:57Z · bob-cli-y7.5] PROPOSED FOLLOW-UP: give the beats e2e vault Bob Prose so the merged Outline live-snapshot path runs in Obsidian — scripts/obsidian-beats-e2e.cjs passes 68/68 with the new merged-Outline block, but its vault has no Bob Prose, so it shows report-only rows; live word counts, stubs, post-only headings, and the updating stamp are covered only by scripts/test-ledger-tools-prose-outline-merged.cjs.

[2026-12-15T04:23:03Z · bob-cli-y7.5] PROPOSED FOLLOW-UP: align-sheet (y7.6) adds gB and the Align sheet to glossary:prose-card and glossary:prose-album — merged-outline rewrote the Beats bullets for the merged Outline and `bob prose align` only, because gB and the sheet did not exist yet; glossary_update=yes covers these strands.

[2026-12-15T04:23:08Z · bob-cli-y7.5] HANDOFF to align-sheet (y7.6): the merged model is proseOutlineMergedModel() in src/249pa (exposes .pending = album align.pending for the ⇄ Align N chip, .plan.align, and per-row .align {action,item} on post-only rows); the Outline header trail is built in 249m proseNoteCardBuildEl as extras [albumLink, stamp], so add the chip there; host options carry it as options.merged in 249n proseNoteCardOpenOptions (already in the paint signature). Beats retires via cabinetBeatsApplies() returning null when proseOutlineMergedActive(); cabinetBeatsOpen falls back to opening Outline.

[2026-12-15T04:23:20Z · bob-cli-y7.5] Merged Outline landed in bob-plugins (deployed via bob plugins sync, 2 copied, no refusal): new fragments 249pa (join of the live Bob Prose snapshot and the saved album report, paired by heading words, ordered by line, with preamble/unsectioned rows, umbrella rollups, album-only anchoring, duplicate/ambiguous rows, and held/updating stamps) and 249pb (rows that reuse 241tm beat rows with guarded writes + Undo, count expand, caret accent, Copy heading, jump-to-heading, parked line, findings), gated on prose_align_v1 with today's two-cabinet layout as the exact fallback; Beats does not mount when merged (Outline keeps rung 1) and the cabinets beats rule applies to Outline when Outline has no rule of its own. Also fixed the y7.3 follow-up: proseNoteCardHeadingMatches now compares heading words. Verified: npm test exit 0 (12231 unit pass / 0 fail, perf 48/48), the new suite's 27 tests, npm run docs:check (all gates), and a live Obsidian e2e against a debug bob from master (68/68, merged-Outline place+Undo, light/dark screenshots). Docs: prose-card.md, cabinets.md, beats-sheet.md. Memory: the Beats bullets in glossary:prose-card/cabinet/prose-album now describe the merged Outline and bob prose align, plus sase memory init; gB/Align are left for y7.6.

## Dependencies

- **Depends on:** [bob-cli-y7.2](bob-cli-y7.2.md) ✓ · ⧖ 2026-12-14
- **Depends on:** [bob-cli-y7.3](bob-cli-y7.3.md) ✓ · ⧖ 2026-12-14
- **Depends on:** [bob-cli-y7.4](bob-cli-y7.4.md) ✓ · ⧖ 2026-12-14
- **Blocks:** [bob-cli-y7.6](bob-cli-y7.6.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y7.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.5/README.md) | [bob-cli-y7.5](bob-cli-y7.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`72aec4e`](https://github.com/bobs-org/bob-cli/commit/72aec4ea313646c425d97520987e47c844d96d54) | docs(memory): describe the merged Outline in the prose glossary | [bob-cli-y7.5](bob-cli-y7.5.md) | 2026-12-14 23:24:13 EST |
| bob-plugins | [`bob-plugins@2aa7b16`](https://github.com/bobs-org/bob-plugins/commit/2aa7b16c670319555e3b811ce6ab15745be7f594) | feat(ledger-tools): merge the album's beats into the Prose Card Outline | [bob-cli-y7.5](bob-cli-y7.5.md) | 2026-12-14 23:24:46 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y7.3][1] | Check whether the merged-outline phase is concurrently editing the same plugin fragments | 1 |
| read-by | [agent:bob-cli-y7.5][2] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-y7.6][3] | Need sibling phases' close notes to learn what landed and what align-sheet builds on | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.6/README.md

<!-- sase:referenced-by:end -->
