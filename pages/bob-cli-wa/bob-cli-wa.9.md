# Bead: bob-cli-wa.9 — Phase verify: live verification in the vault

[Bead Pages](../README.md) / [bob-cli-wa](README.md) / bob-cli-wa.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6c.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6c.plan.md) · **Assignee:** `bob-cli-wa.9` · **Size:** small
**Created:** 2026-12-09 11:13:07 EST · **Closed:** 2026-12-10 12:52:38 EST
**Plan:** [202612/books\_as\_chaptered\_projects.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/books_as_chaptered_projects.md)

## Description

verify: promote Four Thousand Weeks, live-create Algorithms to Live By for Bryan to cancel, and dry-run the classifier on four hard PDFs.

## Notes

[2026-12-10T17:51:41Z · bob-cli-wa.9] VERIFY RESULTS (live vault). (1) Four Thousand Weeks: `bob ref create https://www.audible.com/pd/1250834384 -f overwrite` -> vault adf0da7. book_four_thousand_weeks.md parent [[gtd]], task_type READ, archive_keep off; ^prj kept [created::2026-12-08] [fresh:: 2026-12-08] and its LINKED FROM; 17 #chapter tasks (^ch-intro Ready + 16 [?], Apendix displayed as Appendix); gtd.md lost the row and lists the project; ^find-new-productivity-book relation and the (now done/bob_done.md) mention resolve to book_four_thousand_weeks#^prj; ref note parent/embed/source_chapters/[!chapters] catalog (17 chapters, 5 h 43 min). Re-run dry run = reconcile_untouched, no new project, chapter store reused, writes none. DEFECTS FOUND + FIXED IN PLACE: (a) every book reader (ref show/list/today, sync, Ref Card JSON) ignored the promoted book because books/facts.rs prj_claims_ref only matched a bare [[stem]] link and promotion keeps [[ref/books/<stem>|Title]] -> `bob ref today four_thousand_weeks -d` targeted ^prj; now matches path/.md links, today targets ^ch-intro, show reports book_chapters:0/17. (b) promotion left reconcile non-noop: parent Tasks badge not re-settled and the promoted LINKED FROM not re-sorted after same-note links became cross-note; overwrite/book.rs now settles all postimages and canonicalizes moved LINKED FROM lines (live vault was already settled by a routine reconcile). (c) overwrite stamped the ^prj lane status instead of the chapter-derived status, so a book with read chapters failed verify; overwrite.rs now preserves book_chapters status (two fixtures updated to sync progress first). (2) Algorithms to Live By: live create -> vault 1c9687b, 13 chapters (^ch-intro, ^ch-01..11, ^ch-conclusion) with N pp lengths, front/back matter filtered, path with : & trailing space OK; reconcile/projects-sync dry runs no-op; today -> ^ch-intro; doctor book chapters ok (2 checked). LEFT FOR BRYAN TO CANCEL. (3) Dry runs: Think Stats = Preface + exactly 14 numbered chapters (15 tasks, no subsection leak); GTD = 0 chapters + recovery warning, ^prj unhidden; Mythical Man-Month -c (24-line authored file) = 22 tasks, ^ch-preface/^ch-preface-2, Notes/Index skipped, page lengths; DDIA original PDF refuses (lopdf invalid file trailer, all routes); a mutool-repaired scratch copy shows part descent (Parts I-III) + Preface + ch 1-12 but also Glossary and Colophon as tasks -> FIXED: added glossary/colophon to the skip list + docs/books.md. (4) Obsidian visual inspection with plugins on was not possible from athena (Obsidian runs on the Mac); verified the plugin-facing JSON instead (book object on list/show, kicker current, rows only on show). Gates: just check exit 0 (15265 passed, 0 failed); just docs-check passed; epic-symbols none.

[2026-12-10T17:51:58Z · bob-cli-wa.9] PROPOSED FOLLOW-UP: Born book ^prj has no title — books/plan.rs renders `- [ ] #task #prj #ref [[<id>]] … ^prj`, so the parent Projects catalog row reads `[[book_algorithms_to_live_by]] — algorithms_to_live_by` and the ^prj/embed show the stem, while a promoted ^prj reads `Read [[ref/books/<id>|Title]]!` (catalog row "Read Four Thousand Weeks!"). Align birth with promotion (title alias + Read…!), then update docs/books.md born shape, the glossary Book Project strand sample, and birth tests.

[2026-12-10T17:52:03Z · bob-cli-wa.9] PROPOSED FOLLOW-UP: Flat outlines carry the last part onto trailing back units — Four Thousand Weeks chapters.json gives Afterword: Beyond Hope and Appendix `part: Part II: Beyond Control`, so the catalog lists them under Part II although the book prints them after the parts. Consider ending the current part at afterword/appendix/epilogue/conclusion for flat (Audible/authored) sources; stored chapters.json files are write-once, so only new births change.

[2026-12-10T17:52:09Z · bob-cli-wa.9] PROPOSED FOLLOW-UP: `bob ref create <local.pdf>` refuses PDFs with a broken xref table on every route (DDIA: `read PDF …: couldn't parse input: invalid file trailer`; pdfinfo reads it, mutool clean repairs it) — not books-specific; consider a repair/fallback load. Separately, a dry run on that 613-page 25 MB PDF takes ~95 s in release even with -W (debug build >15 min), so the slowness is in the general local-PDF path, not outline code.

[2026-12-10T17:52:14Z · bob-cli-wa.9] PROPOSED FOLLOW-UP: `-f overwrite -s <status>` on a chaptered book with chapter progress stamps the explicit status on the replacement marker, but the chapter-derived status wins at post-write verify, so the overwrite rolls back with verify_failed (reproduced in book_execute_title_change_keeps_protected_chapters with the fixture default -s next). Refuse -s up front for books whose status derives from chapters, or define how -s maps onto the ^prj lane.

[2026-12-10T17:52:18Z · bob-cli-wa.9] PROPOSED FOLLOW-UP: transplant::repair_moved_fragment (shared by task move, merge, split, reparent archive) rewrites same-note `[[#^id]]` LINKED FROM entries to `[[note#^id]]` without re-sorting, which can leave a reconcile `canonicalized` LINKED FROM update after a move. Promotion now canonicalizes locally (overwrite/book.rs canonicalize_linked_from_lines); check `bob task move` for the same gap and lift the re-sort into the shared helper if present.

[2026-12-10T17:52:23Z · bob-cli-wa.9] PROPOSED FOLLOW-UP: Plan-vs-shipped deviations for the land agent to settle: (1) first chapter carries no [fresh::] at birth or promotion (epic note #1); classic reading-task birth stamps none either and the Task Freshness glossary says automation never stamps, so recommend settling in favor of shipped behavior (docs/books.md already matches). (2) pipeline_version is still highlights-ref-mvp-4 though the plan said bump it. (3) promotion stamps ^ch-intro [created::] with the classic task's date (2026-12-08), not the promotion day the plan sample showed.

[2026-12-10T17:52:38Z · bob-cli-wa.9] Live verification done (see note #1): Four Thousand Weeks promoted in place (vault adf0da7, 17 chapters, links repaired, re-run is reconcile_untouched); Algorithms to Live By live-created (vault 1c9687b, 13 chapters) and left for Bryan to cancel; Think Stats/GTD/Mythical Man-Month/DDIA(repaired copy) dry runs recorded. Fixed in place: promoted ^prj path link now recognized by book readers (ref today targets ^ch-intro), promotion settles the cut parent and re-sorts LINKED FROM, overwrite keeps chapter-derived status, glossary/colophon skipped as back matter. just check exit 0 (15265 passed), just docs-check passed, epic-symbols none. Obsidian visual check not possible from athena; 6 PROPOSED FOLLOW-UPs recorded.

## Dependencies

- **Depends on:** [bob-cli-wa.8](bob-cli-wa.8.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wa.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.9/README.md) | [bob-cli-wa.9](bob-cli-wa.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`126810c`](https://github.com/bobs-org/bob-cli/commit/126810c096a0f05a258cf5614ab08a313fa23198) | fix(books): settle promoted books and recognize their path-linked ^prj | [bob-cli-wa.9](bob-cli-wa.9.md) | 2026-12-10 12:53:45 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wa.8][1] | Need shipped behavior and close notes of sibling phases to document books contract accurately | 1 |
| read-by | [agent:bob-cli-wa.9][2] | Confirm verify notes and follow-ups recorded before closing | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.8/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.9/README.md

<!-- sase:referenced-by:end -->
