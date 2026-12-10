# Bead: bob-cli-wa.8 — Phase docs: contract docs and glossary

[Bead Pages](../README.md) / [bob-cli-wa](README.md) / bob-cli-wa.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6c.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6c.plan.md) · **Assignee:** `bob-cli-wa.8` · **Size:** medium
**Created:** 2026-12-09 11:13:07 EST · **Closed:** 2026-12-10 10:47:03 EST
**Plan:** [202612/books\_as\_chaptered\_projects.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/books_as_chaptered_projects.md)

## Description

docs: docs/books.md contract, corrected reference docs, and the Book Project and Chapter Task glossary strands per the memory decisions.

## Notes

[2026-12-10T07:10:50Z · bob-cli-wa.7.1.land] From bob-cli-wa.7.1.2 note #2, triaged by bob-cli-wa.7.1.land: add Chapters to bob-plugins docs/cabinets.md and align Ref Card wording after child repair tale lands. Rank 50, rung 1 vs Properties 0, chapter counts/current/remaining-length header, proportional-or-equal accessible spine and stored-callout fail-open boundary. Child plan reserves docs/memory for this phase. Review the final child close note for repaired lifecycle and screenshot evidence.

[2026-12-10T15:46:32Z · bob-cli-wa.8] PROPOSED FOLLOW-UP: Chapters catalog and doctor use file order, so a closed chapter reorders the catalog and trips a false doctor warning — repro (scratch vault, authored 4-chapter book): close ^ch-intro, `bob task reconcile` moves it under `### Done & Canceled`, then `bob ref scan -w` re-renders the ref catalog with Introduction LAST and `bob ref doctor` warns "book chapters: warn (1 damaged · …: chapter tasks are out of outline order)". Cause: src/native/books/maintenance.rs catalog_outline_for_project and chapter_chain_issues read chapter tasks in file order (read_chapter_tasks), but status grouping always reorders them (Ready intake, Next & In Progress, Blocked, Done & Canceled). The epic plan and docs/books.md require reading (chain) order; use the Depends-On chain order (books::facts order_chapters, chapters.json fallback) for both. Catalog-phase scope; will surface in the verify phase as soon as a chapter closes.

[2026-12-10T15:46:37Z · bob-cli-wa.8] PROPOSED FOLLOW-UP: Authored `-c` time locators double as lengths — src/native/books/sources/authored.rs turns a ` | 18:48` locator into both an audio_ms locator and a Length::Minutes of the same offset (18 min), so a start offset is read as a chapter duration. Either derive audio lengths from consecutive offsets the way page lengths are, or define the grammar as a duration. docs/books.md documents the shipped behavior ("also shown as the chapter's whole-minute length") and needs a touch if this changes.

[2026-12-10T15:46:43Z · bob-cli-wa.8] PROPOSED FOLLOW-UP: Retarget two docs pointers once docs/books.md is published — (1) bob-plugins docs/ref-card.md links to https://bobs-org.github.io/highlights-create/#book-births because the plugin docs-check validates against published bob-cli master, which has no /books/ page yet; switch it to https://bobs-org.github.io/books/ after this lands. (2) If the epic note #1 birth-freshness discrepancy is resolved by stamping [fresh::] on the first chapter, update the docs/books.md "Born shape" sample and bullet (they show [created::] only, matching shipped bytes captured from a real authored birth).

[2026-12-10T15:47:03Z · bob-cli-wa.8] Docs phase done. New contract docs/books.md (object model, born shape captured from a real authored birth, chapter sources/classifier/confidence/authored grammar, chapters.json, -c/-W/-d, fail-open, rereads/overwrite, derived reading state + book JSON + bob ref today, gesture table, capture-link vs Obsidian link, catalog upkeep/doctor, reparent/rename, classic+legacy books, Obsidian/Mac surfaces, plugins-off), registered in docs/_meta/contracts.yml + mkdocs llmstxt list (contract test pins updated 64->65 + README hash). Corrected docs/ref.md (today/chapter targeting + book_blocked, book reading state + book JSON, reparent/rename book branches, doctor book chapters row, Reading Board kicker, Audible intro), highlights-ref-sync.md (Book upkeep), highlights-create.md (chapter-checkbox claim + link), projects.md (^prj book pointer), task-tag-marks.md (Chapter tasks mark). Memory per decisions: new glossary Book Project + Chapter Task, corrected Reference Task, Reference Note, Ref Card rung claim; new decision books-are-read-chapter-by-chapter; sase memory init + just docs-gen. bob-plugins: docs/cabinets.md Chapters row/defaults count/keys/absorption, docs/ref-card.md Chapters section + keys; npm run docs:check passed; bob plugins sync up to date (docs-only). Verified: just docs-check all gates passed; just check exit 0 (15263 passed, 0 failed); epic-symbols none. 3 PROPOSED FOLLOW-UPs recorded (catalog/doctor file-order bug reproduced, authored time-locator length, link/freshness retargets).

## Dependencies

- **Depends on:** [bob-cli-wa.3](bob-cli-wa.3.md) ✓ · ⧖ 2026-12-09
- **Depends on:** [bob-cli-wa.4](bob-cli-wa.4.md) ✓ · ⧖ 2026-12-09
- **Depends on:** [bob-cli-wa.5](bob-cli-wa.5.md) ✓ · ⧖ 2026-12-09
- **Depends on:** [bob-cli-wa.6](bob-cli-wa.6.md) ✓ · ⧖ 2026-12-09
- **Depends on:** [bob-cli-wa.7](bob-cli-wa.7.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-wa.9](bob-cli-wa.9.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wa.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.8/README.md) | [bob-cli-wa.8](bob-cli-wa.8.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c5d3eaf`](https://github.com/bobs-org/bob-cli/commit/c5d3eaf74a1c7edef0c0eb07620c9ac2379f50c1) | docs(books): add the book project contract and chapter glossary | [bob-cli-wa.8](bob-cli-wa.8.md) | 2026-12-10 10:48:08 EST |
| bob-plugins | [`bob-plugins@a77c000`](https://github.com/bobs-org/bob-plugins/commit/a77c000eb66e94c66d4872e92d554f1c8c8d1d32) | docs(cabinets): document the Ref Card Chapters cabinet | [bob-cli-wa.8](bob-cli-wa.8.md) | 2026-12-10 10:48:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wa.8][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-wa.9][2] | Need shipped behavior and close notes of sibling phases to verify live in the vault | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.8/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.9/README.md

<!-- sase:referenced-by:end -->
