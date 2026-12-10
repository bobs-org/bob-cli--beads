# Bead: bob-cli-wa — Books as chaptered projects

[Bead Pages](../README.md) / bob-cli-wa

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6c.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6c.plan.md) · **Assignee:** `bob-cli-wa.land`
**Created:** 2026-12-09 11:13:06 EST · **Closed:** 2026-12-10 14:09:27 EST
**Plan:** [202612/books\_as\_chaptered\_projects.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/books_as_chaptered_projects.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/books_as_chaptered_projects.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-wq][2] | Books epic whose docs/books.md contract the link should target |
| related | file:explicit:3541d1be3e355fe9b5c4e6bf | attached via sase artifact create --bead |
| related | file:explicit:de224112fed811167ffd11fc | attached via sase artifact create --bead |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/books_as_chaptered_projects.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wq/README.md

<!-- sase:links:end -->

## Description

Every new `books` reference is born with a book project whose `^prj` is the book's single reading task and whose residents are one chained chapter task per readable unit; the reference note shows a live chapter catalog (read / up next / blocked); Four Thousand Weeks is promoted in place and a PDF book is filed the same way.

## Notes

[2026-12-10T06:27:44Z · bob-cli-wa.5.1.land] DISCOVERED ISSUE (bob-cli-wa.5.1.land, birth-phase scope): At 4aeec603, src/native/books/plan.rs::plan_book_birth stamps only [created::] on the first open chapter and no [fresh::] anywhere; SettleContext does not add freshness. Source snapshot: file:explicit:3541d1be3e355fe9b5c4e6bf. Parent plan:202612/books_as_chaptered_projects.md explicitly calls for [fresh::] at birth and the live Four Thousand Weeks acceptance expects a fresh intro; child plan:202612/book_project_birth.md also says first chapter Ready and fresh. Read bob-cli-wa.2 and bob-cli-wa.2.1 notes: no deliberate resolution of this discrepancy. This predates the overwrite epic (renderer originated in f7571721; later ee390ecd preserved the created-only behavior). Please reconcile the approved birth freshness contract before parent landing. The overwrite untouched predicate currently treats any fresh field as progress, so if birth changes, integrate that canonical baseline without erasing authored freshness. /sase_new_task triage found no duplicate via bug/all-type regex search and the 1-week task sweeps; active-epic review identifies this parent as the causal owner, so no separate task was created. Evidence is source inspection, not a newly executed test.

[2026-12-10T07:10:45Z · bob-cli-wa.7.1.land] DISCOVERED ISSUE / FOLLOW-UP TRIAGE from bob-cli-wa.7.1.2 note #2: bob-plugins docs/cabinets.md still has no Chapters row or Ref Card book contract after 8e1970cd. The child epic explicitly reserved docs/memory work for this parent, and active docs phase bob-cli-wa.8 owns it. Include Chapters rank 50, rung 1 above Properties 0, header counts/current/remaining length, proportional-or-equal spine, and fail-open stored-catalog behavior in that phase. /sase_new_task search (bug then all task types), last-week task sweeps, and active-epic review found no same-remediation task. No standalone task created: this is causally related parent-epic documentation already assigned to bob-cli-wa.8.

[2026-12-10T13:08:58Z · bob-cli-wa.5.1.land] DISCOVERED ISSUE (bob-cli-wa.5.1.land, moves-phase scope bob-cli-wa.6): CLI test tests/cli/ref_library/rename.rs::book_rename_moves_the_project_pair_and_rewrites_chapter_ids fails deterministically. On clean master 7f47361e: 'bob ref rename ideas weeks -o -f json' exits 1 with {code: not_in_sync, message: 'the reference note and PDF are not in sync: ref/books/ideas.md'}. It already failed at its introducing commit 054ed7cc (feat(ref): reparent and rename book project branches, SASE_BEAD=bob-cli-wa.6), there with {code: preimage_changed, 'plan marker sync for .../lib/books/weeks.pdf: invalid chapters.json pointer .bob/ref-sources/books/ideas--7f63c5f92a77/chapters.json'}. Repro: cargo test --test cli -- ref_library::rename::book_rename_moves_the_project_pair_and_rewrites_chapter_ids (0.13s). Impact: just check exits 101 on master (1 of 4886 cli tests) independent of book overwrite; seed_book_rename_vault scans a PDF-born book then hand-appends chapters, so the fixture or rename's book store-pointer/sync check is the likely root. Not caused by bob-cli-wa.5.1 (fails before any .5.1 commit); recorded here per /sase_new_task instead of a standalone task.

[2026-12-10T14:00:09Z · 1lv--code] DISCOVERED ISSUE corroboration: independently reproduced the existing moves-phase book rename CLI failure on current bob-cli HEAD 7f47361e (see file:explicit:de224112fed811167ffd11fc). The just check rerun reported 4,888 passed / 1 failed; isolated cargo test for book_rename_moves_the_project_pair_and_rewrites_chapter_ids failed with not_in_sync for ref/books/ideas.md. This remains tracked by the existing moves-phase finding; no separate task filed.

[2026-12-10T18:08:02Z · bob-cli-wa.land] LANDER FOLLOW-UP TRIAGE AND SETTLEMENTS (bob-cli-wa.land, 2026-12-10). Read every note on this epic, all nine phases, and nested child epics bob-cli-wa.2.1 / .5.1 / .7.1 with all twelve of their phases.

EPIC NOTES: #1 first-chapter [fresh::] at birth is settled in favor of shipped behavior: the plan's default rested on "matches today's reading-task birth", but classic reading-task birth stamps no [fresh::] (only [created::]), and the Task Freshness glossary plus decisions:fresh-confirms-at-birth / decisions:ready-is-freshness-gated keep automated births unstamped so NEW stays the safety net. docs/books.md already matches; no change. #2 bob-plugins docs/cabinets.md Chapters row: done in docs phase (bob-plugins a77c000e). #3/#4 book rename CLI failure: fixed by 83c1d05c (bob-cli-wc.8.5.land, fixture resync before rename); just check green since (wa.8, wa.9 notes).

PROPOSED FOLLOW-UP outcomes:
- wa.3 #1 and wa.6 #2 (capture template lib test): declined, already fixed upstream (e425353f/51c46237 template fixtures; wa.8/wa.9 just check 0 failed).
- wa.2.1.2 #1, wa.2.1.4 #1: resolved/declined by the wa.2.1 landing (its note #1).
- wa.7.1.2 #2: done by docs phase; #3: done by the wa.7.1 landing's 338/338 real-Obsidian matrix.
- wa.8 #2 (Chapters catalog + doctor use file order, so a closed chapter reorders the catalog and trips a doctor warning): accepted as EPIC WORK (catalog phase defect) - in landing tale.
- wa.8 #3 (authored ` | 18:48` locator doubles as a chapter length): accepted as EPIC WORK - in landing tale.
- wa.8 #4: (1) bob-plugins ref-card.md link retarget -> new task bob-cli-wq (xsmall), since /books/ is not published until the next release-train docs publish; (2) freshness docs touch -> declined, freshness settled as shipped.
- wa.9 #2 (born ^prj has no title, unlike plan target shape and promotion): accepted as EPIC WORK - in landing tale.
- wa.9 #3 (flat outlines carry the last part onto trailing afterword/appendix): accepted as EPIC WORK (classifier output) - in landing tale.
- wa.9 #4: not epic-caused -> new tasks bob-cli-wn (damaged xref/trailer refusal, medium) and bob-cli-wo (95 s large local-PDF dry run, large).
- wa.9 #5 (`-f overwrite -s` on a chaptered book rolls back with verify_failed): accepted as EPIC WORK - in landing tale.
- wa.9 #6 (transplant::repair_moved_fragment leaves LINKED FROM unsorted): predates the epic -> new task bob-cli-wp (small).
- wa.9 #7: (1) fresh settled as above; (2) declined, claim incorrect: pipeline_version WAS bumped highlights-ref-mvp-3 -> mvp-4 in bd9dd0cd; (3) promotion stamping ^ch-intro [created::] with the classic owner's date settled as shipped: overwrite/book.rs uses the owner created date as the canonical baseline that proves chapters untouched and keeps identical reruns byte-stable.
/sase_new_task: searched bug then all-type tasks, swept last-week tasks, reviewed 21 in-progress epics; no duplicates and no other causally owning epic.

INTEGRATION: non-epic commits since fdebac21 reviewed (capture route scopes 2459b827/983b5134/91f1a2dd, root-note glossary sweep b6d4d437, ref-parent landing 06c63b94/5e5a1b0d, freshen-from-colon-links cb89a291, record links, 3a43f48a book catalog heal, 83c1d05c rename fixture); bob-plugins since the plugin phase (32917dda..140fe104). None duplicates or conflicts with the epic; book docs/glossary use "vault root" only in the location sense. epic-symbols: none.

[2026-12-10T19:09:27Z · bob-cli-wa.land] Landing repairs complete. Five fixes: (1) catalog/doctor use chain order via shared chain_order_indices (cargo test --lib native::books 75 passed; cli book_birth 26 passed); (2) authored audio lengths derive from consecutive starts (unit tests consecutive/last/non-monotonic pass); (3) born ^prj carries title Read [[ref/books/<id>|<Title>]]! via BookBirthPlanInput.reference_title (plan tests + overwrite book 33 passed; cli fixtures updated); (4) closing units (conclusion/epilogue/afterword/appendix) end flat part via is_closing_unit in all four sources (Four Thousand Weeks 17 units keep IDs, afterword/appendix part None; nested keeps part); (5) overwrite -s mismatch refuses exit 2 book_status_derived (unit test + 133 overwrite tests pass). Land audit: all nine phases closed, nested child epics reviewed. Settlements hold: no [fresh::] at birth, pipeline_version mvp-4, promotion created uses classic owner date. Follow-ups filed as wn/wo/wp/wq, not worked here. Integration: non-epic commits since fdebac21 and bob-plugins since plugin phase show no conflicts. Verify: cargo fmt clean, just docs-gen/check pass, scaratch birth via cli book_birth 26 passed, reconcile/projects-sync no-ops via born_settled tests; live Obsidian visual check not possible from athena, covered by wa.7.1.1 338/338 cabinet matrix, live look left for Bryan.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-wa.1](bob-cli-wa.1.md) | Phase outline: book outline model and chapter sources | ✓ closed | medium | 2026-12-09 | 1 | 1 |
| [bob-cli-wa.2](bob-cli-wa.2.md) | Phase birth: book project birth at the shared layer | ✓ closed | large | 2026-12-09 | 1 | 0 |
| [bob-cli-wa.3](bob-cli-wa.3.md) | Phase state: reading state, JSON, and \`bob ref today\` | ✓ closed | medium | 2026-12-09 | 1 | 1 |
| [bob-cli-wa.4](bob-cli-wa.4.md) | Phase catalog: Chapters projection upkeep, scan backstop, doctor | ✓ closed | medium | 2026-12-09 | 1 | 9 |
| [bob-cli-wa.5](bob-cli-wa.5.md) | Phase promotion: overwrite promotion and chapter reconciliation | ✓ closed | large | 2026-12-09 | 1 | 0 |
| [bob-cli-wa.6](bob-cli-wa.6.md) | Phase moves: reparent and rename book branches | ✓ closed | medium | 2026-12-09 | 1 | 2 |
| [bob-cli-wa.7](bob-cli-wa.7.md) | Phase plugins: Chapters cabinet and queue kickers (bob-plugins) | ✓ closed | large | 2026-12-09 | 1 | 0 |
| [bob-cli-wa.8](bob-cli-wa.8.md) | Phase docs: contract docs and glossary | ✓ closed | medium | 2026-12-09 | 1 | 2 |
| [bob-cli-wa.9](bob-cli-wa.9.md) | Phase verify: live verification in the vault | ✓ closed | small | 2026-12-09 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-wa: Books as chaptered projects [closed]"]
    n1["bob-cli-wa.1: Phase outline: book outline model and chapter sources [closed]"]
    n2["bob-cli-wa.2: Phase birth: book project birth at the shared layer [closed]"]
    n3["bob-cli-wa.2.1: Book project birth at the shared reference layer [closed]"]
    n4["bob-cli-wa.2.1.1: Durable book birth inputs and chapter source storage [closed]"]
    n5["bob-cli-wa.2.1.2: Settled book project and reference catalog planning [closed]"]
    n6["bob-cli-wa.2.1.3: Shared guarded book birth execution [closed]"]
    n7["bob-cli-wa.2.1.4: Book creation flags, complete previews, and acceptance [closed]"]
    n8["bob-cli-wa.3: Phase state: reading state, JSON, and `bob ref today` [closed]"]
    n9["bob-cli-wa.4: Phase catalog: Chapters projection upkeep, scan backstop, doctor [closed]"]
    n10["bob-cli-wa.5: Phase promotion: overwrite promotion and chapter reconciliation [closed]"]
    n11["bob-cli-wa.5.1: Book overwrite promotion and chapter reconciliation [closed]"]
    n12["bob-cli-wa.5.1.1: Plan classic book promotion and link repair [closed]"]
    n13["bob-cli-wa.5.1.2: Execute book promotion through overwrite recovery [closed]"]
    n14["bob-cli-wa.5.1.3: Reconcile existing book chapters without losing work [closed]"]
    n15["bob-cli-wa.5.1.4: Enable book overwrite routes and complete acceptance tests [closed]"]
    n16["bob-cli-wa.6: Phase moves: reparent and rename book branches [closed]"]
    n17["bob-cli-wa.7: Phase plugins: Chapters cabinet and queue kickers (bob-plugins) [closed]"]
    n18["bob-cli-wa.7.1: Book chapter cabinets, navigation, and queue progress [closed]"]
    n19["bob-cli-wa.7.1.1: Book detail service and Reading Board progress [closed]"]
    n20["bob-cli-wa.7.1.2: Ref Card Chapters cabinet and stored-callout fallback [closed]"]
    n21["bob-cli-wa.7.1.3: Chapter mark and source-opening gesture [closed]"]
    n22["bob-cli-wa.7.1.4: Bob Refs chapter progress captions [closed]"]
    n23["bob-cli-wa.8: Phase docs: contract docs and glossary [closed]"]
    n24["bob-cli-wa.9: Phase verify: live verification in the vault [closed]"]
    n0 --> n1
    n0 --> n2
    n2 --> n3
    n3 --> n4
    n3 --> n5
    n3 --> n6
    n3 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n10 --> n11
    n11 --> n12
    n11 --> n13
    n11 --> n14
    n11 --> n15
    n0 --> n16
    n0 --> n17
    n17 --> n18
    n18 --> n19
    n18 --> n20
    n18 --> n21
    n18 --> n22
    n0 --> n23
    n0 --> n24
    n1 -.-> n2
    n2 -.-> n8
    n2 -.-> n9
    n2 -.-> n10
    n2 -.-> n16
    n4 -.-> n5
    n5 -.-> n6
    n6 -.-> n7
    n8 -.-> n17
    n8 -.-> n23
    n9 -.-> n17
    n9 -.-> n23
    n10 -.-> n23
    n12 -.-> n13
    n13 -.-> n14
    n14 -.-> n15
    n16 -.-> n23
    n17 -.-> n23
    n19 -.-> n20
    n19 -.-> n21
    n20 -.-> n21
    n23 -.-> n24
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wa.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.1.md) | [bob-cli-wa.1](bob-cli-wa.1.md) | 1 |
| [bbugyi200.athena.bob-cli-wa.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.2.md) | [bob-cli-wa.2](bob-cli-wa.2.md) | 0 |
| [bbugyi200.athena.bob-cli-wa.2.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.2.1.1/README.md) | [bob-cli-wa.2.1.1](bob-cli-wa.2.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-wa.2.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.2.1.2/README.md) | [bob-cli-wa.2.1.2](bob-cli-wa.2.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-wa.2.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.2.1.3.md) | [bob-cli-wa.2.1.3](bob-cli-wa.2.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-wa.2.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.2.1.4/README.md) | [bob-cli-wa.2.1.4](bob-cli-wa.2.1.4.md) | 1 |
| [bbugyi200.athena.bob-cli-wa.2.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.2.1.land.md) | [bob-cli-wa.2.1](bob-cli-wa.2.1.md) | 3 |
| [bbugyi200.athena.bob-cli-wa.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.3/README.md) | [bob-cli-wa.3](bob-cli-wa.3.md) | 1 |
| [bbugyi200.athena.bob-cli-wa.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.4.md) | [bob-cli-wa.4](bob-cli-wa.4.md) | 9 |
| [bbugyi200.athena.bob-cli-wa.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.5.md) | [bob-cli-wa.5](bob-cli-wa.5.md) | 0 |
| [bbugyi200.athena.bob-cli-wa.5.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.5.1.1/README.md) | [bob-cli-wa.5.1.1](bob-cli-wa.5.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-wa.5.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.5.1.2.md) | [bob-cli-wa.5.1.2](bob-cli-wa.5.1.2.md) | 2 |
| [bbugyi200.athena.bob-cli-wa.5.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.5.1.3/README.md) | [bob-cli-wa.5.1.3](bob-cli-wa.5.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-wa.5.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.5.1.4/README.md) | [bob-cli-wa.5.1.4](bob-cli-wa.5.1.4.md) | 1 |
| [bbugyi200.athena.bob-cli-wa.5.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.5.1.land.md) | [bob-cli-wa.5.1](bob-cli-wa.5.1.md) | 3 |
| [bbugyi200.athena.bob-cli-wa.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.6.md) | [bob-cli-wa.6](bob-cli-wa.6.md) | 2 |
| [bbugyi200.athena.bob-cli-wa.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.7.md) | [bob-cli-wa.7](bob-cli-wa.7.md) | 0 |
| [bbugyi200.athena.bob-cli-wa.7.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.7.1.1.md) | [bob-cli-wa.7.1.1](bob-cli-wa.7.1.1.md) | 3 |
| [bbugyi200.athena.bob-cli-wa.7.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.7.1.2/README.md) | [bob-cli-wa.7.1.2](bob-cli-wa.7.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-wa.7.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.7.1.3/README.md) | [bob-cli-wa.7.1.3](bob-cli-wa.7.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-wa.7.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.7.1.4.md) | [bob-cli-wa.7.1.4](bob-cli-wa.7.1.4.md) | 0 |
| [bbugyi200.athena.bob-cli-wa.7.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.7.1.land.md) | [bob-cli-wa.7.1](bob-cli-wa.7.1.md) | 6 |
| [bbugyi200.athena.bob-cli-wa.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.8/README.md) | [bob-cli-wa.8](bob-cli-wa.8.md) | 2 |
| [bbugyi200.athena.bob-cli-wa.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.9/README.md) | [bob-cli-wa.9](bob-cli-wa.9.md) | 1 |
| [bbugyi200.athena.bob-cli-wa.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.land.md) | [bob-cli-wa](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`fdebac2`](https://github.com/bobs-org/bob-cli/commit/fdebac212e07b1dbb8f6152501dd944ae6816bce) | feat(ref): add book outline model and create dry-run chapter outline | [bob-cli-wa.1](bob-cli-wa.1.md) | 2026-12-09 12:24:35 EST |
| bob-cli | [`7ff6ccc`](https://github.com/bobs-org/bob-cli/commit/7ff6cccdbeefeb75ec4027901ab2984c5834ebf2) | feat(books): add durable book birth inputs | [bob-cli-wa.2.1.1](bob-cli-wa.2.1.1.md) | 2026-12-09 13:04:17 EST |
| bob-cli | [`f757172`](https://github.com/bobs-org/bob-cli/commit/f75717219104cdff2b5040460cb476473c3a17f7) | feat(books): add settled book birth plan and reference catalog | [bob-cli-wa.2.1.2](bob-cli-wa.2.1.2.md) | 2026-12-09 13:42:21 EST |
| bob-cli | [`bd9dd0c`](https://github.com/bobs-org/bob-cli/commit/bd9dd0cd39a40120ab7faeabf2ff34f91b22be0e) | feat(ref): execute shared guarded book project birth | [bob-cli-wa.2.1.3](bob-cli-wa.2.1.3.md) | 2026-12-09 15:55:59 EST |
| bob-cli | [`b0a191f`](https://github.com/bobs-org/bob-cli/commit/b0a191f86b84646a41f83ff8a54abadc5bed2838) | feat(ref): add chapters and whole-book birth to ref create | [bob-cli-wa.2.1.4](bob-cli-wa.2.1.4.md) | 2026-12-09 17:54:41 EST |
| bob-cli | [`e14edbf`](https://github.com/bobs-org/bob-cli/commit/e14edbf75a185eb59925ad0c6d4cc0e3e48cbd35) | chore(books): drop transitional dead-code allows after book birth landed | [bob-cli-wa.2.1](bob-cli-wa.2.1.md) | 2026-12-09 18:30:07 EST |
| bob-cli | [`ee390ec`](https://github.com/bobs-org/bob-cli/commit/ee390ecd1462a4cce3ca4d13c13a1ce8fa436ae6) | fix(books)!: settle book births under authored-confidence honor branch | [bob-cli-wa.2.1](bob-cli-wa.2.1.md) | 2026-12-09 19:14:53 EST |
| bob-cli--plans | [`bob-cli--plans@5b13199`](https://github.com/bobs-org/bob-cli--plans/commit/5b13199e7b303ec211b252d89a05bb75a957082b) | docs(plans): record approved book\_project\_birth plan status | [bob-cli-wa.2.1](bob-cli-wa.2.1.md) | 2026-12-09 19:15:42 EST |
| bob-cli | [`c255a75`](https://github.com/bobs-org/bob-cli/commit/c255a752dd99a6f5912cef0ab455a5966bdf8476) | feat(ref): maintain book chapter catalogs | [bob-cli-wa.4](bob-cli-wa.4.md) | 2026-12-09 19:26:51 EST |
| bob-cli | [`4a8c0ca`](https://github.com/bobs-org/bob-cli/commit/4a8c0cad69483286137291ae7ce8775ad263fb4b) | fix(books): repair catalog maintenance call sites | [bob-cli-wa.4](bob-cli-wa.4.md) | 2026-12-09 19:36:14 EST |
| bob-cli | [`6be7856`](https://github.com/bobs-org/bob-cli/commit/6be7856cf8a6b4982b4c24e85e565054661ed077) | feat(overwrite): plan classic book promotion overlay | [bob-cli-wa.5.1.1](bob-cli-wa.5.1.1.md) | 2026-12-09 19:58:44 EST |
| bob-cli | [`28db1ef`](https://github.com/bobs-org/bob-cli/commit/28db1ef7f5688c49d977d5eaaca8abd772f9edb4) | fix(books): preserve chapter catalog scan stability | [bob-cli-wa.4](bob-cli-wa.4.md) | 2026-12-09 20:11:41 EST |
| bob-cli | [`054ed7c`](https://github.com/bobs-org/bob-cli/commit/054ed7cc127eec7bda3dd27f0cfb0e738e7f2169) | feat(ref): reparent and rename book project branches | [bob-cli-wa.6](bob-cli-wa.6.md) | 2026-12-09 20:12:10 EST |
| bob-plugins | [`bob-plugins@b3dfc52`](https://github.com/bobs-org/bob-plugins/commit/b3dfc5214b777d24694da7084eca6630b04582f4) | feat(navigation-hotkeys): reparent ^prj book reading tasks | [bob-cli-wa.6](bob-cli-wa.6.md) | 2026-12-09 20:12:53 EST |
| bob-cli | [`51c4623`](https://github.com/bobs-org/bob-cli/commit/51c462377218996b1973315e7d1b786e7a807d9e) | fix(capture): sync grammar 48 fixtures and docs | [bob-cli-wa.4](bob-cli-wa.4.md) | 2026-12-09 20:36:15 EST |
| bob-cli | [`67ca1ea`](https://github.com/bobs-org/bob-cli/commit/67ca1eaf6fd3644ff2f367bbd15647460ba90b81) | feat(highlights): implement book promotion transaction | [bob-cli-wa.5.1.2](bob-cli-wa.5.1.2.md) | 2026-12-09 20:59:51 EST |
| bob-cli | [`fc1d5a4`](https://github.com/bobs-org/bob-cli/commit/fc1d5a4c4afa2e399ba9af04907111fa3ce3b545) | feat(ref)!: chapter-derived reading state, book JSON, and today chapter targeting | [bob-cli-wa.3](bob-cli-wa.3.md) | 2026-12-09 21:03:47 EST |
| bob-cli | [`e425353`](https://github.com/bobs-org/bob-cli/commit/e425353fcce32ecb209be2a49fbfc71271752b27) | fix: preserve renamed book pointers and route template references | [bob-cli-wa.4](bob-cli-wa.4.md) | 2026-12-09 21:11:39 EST |
| bob-cli | [`4962489`](https://github.com/bobs-org/bob-cli/commit/4962489f9f22e9c19f50c50891ed2e75e7054c15) | fix: align overwrite ownership proofs with planned output | [bob-cli-wa.4](bob-cli-wa.4.md) | 2026-12-09 21:31:43 EST |
| bob-cli | [`6e4bbc8`](https://github.com/bobs-org/bob-cli/commit/6e4bbc85fe5912dfbc21674a7a988bf08caaa3f1) | fix(ref): link chapter catalog to book project | [bob-cli-wa.4](bob-cli-wa.4.md) | 2026-12-09 21:58:06 EST |
| bob-cli | [`58c0a11`](https://github.com/bobs-org/bob-cli/commit/58c0a119816bc9569351d13745ead6737f38abb7) | fix(ref): use extensionless chapter project links | [bob-cli-wa.4](bob-cli-wa.4.md) | 2026-12-09 22:17:04 EST |
| bob-cli | [`23c4d7f`](https://github.com/bobs-org/bob-cli/commit/23c4d7f3c8e813e428f608f58da49163478b606e) | fix(highlights): align book overwrite verification and recovery | [bob-cli-wa.5.1.2](bob-cli-wa.5.1.2.md) | 2026-12-09 22:30:44 EST |
| bob-cli | [`b3cfd62`](https://github.com/bobs-org/bob-cli/commit/b3cfd62373e756c93ae9460de8538776e5c1d98b) | fix(ref): keep overwrite book promotion retryable | [bob-cli-wa.4](bob-cli-wa.4.md) | 2026-12-09 23:28:15 EST |
| bob-cli | [`7b19081`](https://github.com/bobs-org/bob-cli/commit/7b19081e75868e80827a9f27615743e0d71cc876) | feat(highlights-ref): reconcile untouched vs protected book overwrite | [bob-cli-wa.5.1.3](bob-cli-wa.5.1.3.md) | 2026-12-09 23:35:54 EST |
| bob-plugins | [`bob-plugins@5c8cb6e`](https://github.com/bobs-org/bob-plugins/commit/5c8cb6e60d2960fcc827d87c5cb3dd7d59889d2d) | feat(book-progress): add detail cache and board rollups | [bob-cli-wa.7.1.1](bob-cli-wa.7.1.1.md) | 2026-12-10 00:25:20 EST |
| bob-plugins | [`bob-plugins@7823f4f`](https://github.com/bobs-org/bob-plugins/commit/7823f4f78d9c35b0675d135bbfaebcb753aa4003) | fix(book-progress): settle detail refresh and board tests | [bob-cli-wa.7.1.1](bob-cli-wa.7.1.1.md) | 2026-12-10 00:39:39 EST |
| bob-plugins | [`bob-plugins@62c9da9`](https://github.com/bobs-org/bob-plugins/commit/62c9da97edd0c7f0d941aeb754ba5d1f7df302e3) | feat(bob-ledger-tools): add book progress and detail service | [bob-cli-wa.7.1.1](bob-cli-wa.7.1.1.md) | 2026-12-10 00:44:18 EST |
| bob-cli | [`4aeec60`](https://github.com/bobs-org/bob-cli/commit/4aeec603d745e766b45366af0453aa7e549194bf) | feat(highlights): complete book overwrite support | [bob-cli-wa.5.1.4](bob-cli-wa.5.1.4.md) | 2026-12-10 01:18:16 EST |
| bob-plugins | [`bob-plugins@72e83cb`](https://github.com/bobs-org/bob-plugins/commit/72e83cbe16ca69d6ec3fc60ce7edcf3e913e402b) | feat(cabinets): absorb stored chapters into the Ref Card | [bob-cli-wa.7.1.2](bob-cli-wa.7.1.2.md) | 2026-12-10 01:34:42 EST |
| bob-plugins | [`bob-plugins@8e1970c`](https://github.com/bobs-org/bob-plugins/commit/8e1970cd8e7847be9dd0f4a17b432e474a19658e) | feat(chapters): chapter task mark and Cmd+Enter source opening | [bob-cli-wa.7.1.3](bob-cli-wa.7.1.3.md) | 2026-12-10 02:03:38 EST |
| bob-plugins | [`bob-plugins@02bf9dc`](https://github.com/bobs-org/bob-plugins/commit/02bf9dcfd0ff4b850cc264f4860438d48b4000fb) | feat(cabinets): harden book chapter ownership and lifecycle | [bob-cli-wa.7.1](bob-cli-wa.7.1.md) | 2026-12-10 02:53:59 EST |
| bob-plugins | [`bob-plugins@3117155`](https://github.com/bobs-org/bob-plugins/commit/3117155a2670a5b20dd127dc6d0d2f7fd3521f03) | fix(chapters): load mounted books from cached source | [bob-cli-wa.7.1](bob-cli-wa.7.1.md) | 2026-12-10 03:08:01 EST |
| bob-plugins | [`bob-plugins@8c0366a`](https://github.com/bobs-org/bob-plugins/commit/8c0366acc4c745e1b54920e0758d49f2eaceaf13) | fix(chapters): ship the cached-source fallback in the generated bundle | [bob-cli-wa.7.1](bob-cli-wa.7.1.md) | 2026-12-10 03:20:47 EST |
| bob-plugins | [`bob-plugins@2b335af`](https://github.com/bobs-org/bob-plugins/commit/2b335af0ae801044a65ebd9d0928490f94735d1f) | fix(cabinets): keep Electron TMPDIR short enough for Chromium sockets | [bob-cli-wa.7.1](bob-cli-wa.7.1.md) | 2026-12-10 03:28:55 EST |
| bob-plugins | [`bob-plugins@32917dd`](https://github.com/bobs-org/bob-plugins/commit/32917ddacee07fe900615d01e9e11a12ae6ed2a3) | fix(cabinets): show ref Properties from collapsed cards and harden acceptance probes | [bob-cli-wa.7.1](bob-cli-wa.7.1.md) | 2026-12-10 07:04:27 EST |
| bob-plugins | [`bob-plugins@c884fc4`](https://github.com/bobs-org/bob-plugins/commit/c884fc4000f6acea65947c251992a286d92c398e) | fix(ledger-tools): rebuild direct-children index on metadata change | [bob-cli-wa.7.1](bob-cli-wa.7.1.md) | 2026-12-10 07:27:54 EST |
| bob-cli | [`9014326`](https://github.com/bobs-org/bob-cli/commit/9014326a7f5d3020506a6173b1db643613f82d1e) | fix(highlights): harden book overwrite reconciliation and previews | [bob-cli-wa.5.1](bob-cli-wa.5.1.md) | 2026-12-10 08:14:21 EST |
| bob-cli | [`ea2924d`](https://github.com/bobs-org/bob-cli/commit/ea2924d440bdc0230c3d9c49f4e2eaaa80c52d8c) | feat(highlights): map classic book promotion anatomy and finish overwrite landing | [bob-cli-wa.5.1](bob-cli-wa.5.1.md) | 2026-12-10 09:15:51 EST |
| bob-cli--plans | [`bob-cli--plans@721f321`](https://github.com/bobs-org/bob-cli--plans/commit/721f321c7e613670244f5ac95ea26c902307a7f8) | docs(plans): mark book overwrite landing plans done | [bob-cli-wa.5.1](bob-cli-wa.5.1.md) | 2026-12-10 09:16:49 EST |
| bob-cli | [`c5d3eaf`](https://github.com/bobs-org/bob-cli/commit/c5d3eaf74a1c7edef0c0eb07620c9ac2379f50c1) | docs(books): add the book project contract and chapter glossary | [bob-cli-wa.8](bob-cli-wa.8.md) | 2026-12-10 10:48:08 EST |
| bob-plugins | [`bob-plugins@a77c000`](https://github.com/bobs-org/bob-plugins/commit/a77c000eb66e94c66d4872e92d554f1c8c8d1d32) | docs(cabinets): document the Ref Card Chapters cabinet | [bob-cli-wa.8](bob-cli-wa.8.md) | 2026-12-10 10:48:55 EST |
| bob-cli | [`126810c`](https://github.com/bobs-org/bob-cli/commit/126810c096a0f05a258cf5614ab08a313fa23198) | fix(books): settle promoted books and recognize their path-linked ^prj | [bob-cli-wa.9](bob-cli-wa.9.md) | 2026-12-10 12:53:45 EST |
| bob-cli | [`e567457`](https://github.com/bobs-org/bob-cli/commit/e567457eb77ff314c30c16af26ddbbf2ae5c9349) | fix(books): land chaptered-book repairs from wa audit | [bob-cli-wa](README.md) | 2026-12-10 14:11:02 EST |
| bob-cli--plans | [`bob-cli--plans@4599087`](https://github.com/bobs-org/bob-cli--plans/commit/45990873fcbb607b8d13db188b8b54c80255246b) | chore(plans): mark books\_as\_chaptered\_projects done | [bob-cli-wa](README.md) | 2026-12-10 14:12:01 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1lv--code][1] | Confirm whether the independently reproduced book rename test failure is already owned by this active epic | 1 |
| read-by | [agent:bob-cli-wa.3][2] | need epic plan context for phase 3 | 1 |
| read-by | [agent:bob-cli-wa.5.1.land][3] | Need the active parent epic scope and notes to route a discovered rename test failure | 2 |
| read-by | [agent:bob-cli-wa.8][4] | Need epic context and child phase notes | 1 |
| read-by | [agent:bob-cli-wa.9][5] | Need shipped behavior and close notes of sibling phases to verify live in the vault | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1lv.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.5.1.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.8/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.9/README.md

<!-- sase:referenced-by:end -->
