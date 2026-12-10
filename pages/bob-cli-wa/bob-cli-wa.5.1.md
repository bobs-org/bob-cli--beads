# Bead: bob-cli-wa.5.1 — Book overwrite promotion and chapter reconciliation

[Bead Pages](../README.md) / [bob-cli-wa.5](bob-cli-wa.5.md) / bob-cli-wa.5.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wa.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.5.md) · **Assignee:** `bob-cli-wa.5.1.land`
**Created:** 2026-12-09 19:18:35 EST
**Plan:** [202612/book\_overwrite\_promotion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/book_overwrite_promotion.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/book_overwrite_promotion.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/book_overwrite_promotion.md

<!-- sase:links:end -->

## Description

Complete bob-cli-wa.5 with atomic classic-book promotion, complete task-link repair, safe chapter reconciliation, and faithful read-only overwrite previews.

## Notes

[2026-12-10T06:28:19Z · bob-cli-wa.5.1.land] LANDING AUDIT AND FOLLOW-UP TRIAGE: Read this epic (no prior notes), every note on closed phases bob-cli-wa.5.1.1-.4, plan:202612/book_overwrite_promotion.md, parent plan and phase bob-cli-wa.5, all cited governing decisions, the actual overlay/executor/routes/catalog code and acceptance tests, and the epic commit history (6be7856c, 67ca1eaf, 23c4d7f3, 7b19081e, 4aeec603). Fetched origin/master; no commits beyond HEAD 4aeec603. Later sibling commits reviewed: rename/reparent 054ed7cc, state/today fc1d5a4c, catalog/store fixes 28db1ef7/e425353f/6e4bbc85/58c0a119, ownership/retry/archive fixes 4962489f/3a43f48a/b3cfd623; retain these integrations. Other later commits are capture grammar/docs, with no new overwrite consumer. Implemented foundations and existing recovery/17-unit Audible tests are present, but source audit finds remaining epic work: splice_chapter_blocks removes nonchapter content between chapters; untouched classification ignores authored type values/tags; link protection misses supported .md/relative forms and authored same-note/ref-note consumers; promotion does not map notes/drawers/requirements to project anatomy; reconciliation does not plan explicit owner status/title changes; initial-to-locked comparison omits overlay equality; per-file rewrite previews report the source owner path instead of consumer paths and label protected/read-only inputs as writes; locator-only diffs and Markdown preview/final source parity need completion. Empty-to-chapter replacement also needs settled #hide/grouping acceptance. These belong to the epic, not follow-up tasks. A medium tale in sase_plan_book_overwrite_landing_repairs.md will finish only these gaps, run focused tests plus just check/docs-check, and close this epic and parent phase bob-cli-wa.5 in the coder turn. No just check or check-full run in this audit; findings are static code evidence, not claimed new passing tests. epic-symbols for this epic and bob-cli-wa.5 both report none; current justfile has no fix/symvision recipe. FOLLOW-UP OUTCOMES: every child note reviewed; zero PROPOSED FOLLOW-UP entries, hence none accepted or declined from phases. One separate lander discovery predates this child: the birth renderer lacks the parent plan's explicit first-chapter fresh stamp. Used /sase_new_task, searched bug/all-type tasks and swept the last week, reviewed active epics; no duplicate. Recorded DISCOVERED ISSUE on causally owning active epic bob-cli-wa with source snapshot file:explicit:3541d1be3e355fe9b5c4e6bf and attribution to birth phase bob-cli-wa.2/child bob-cli-wa.2.1; no standalone task. This child remains open pending its repair tale; do not force-close it.

[2026-12-10T13:13:04Z · bob-cli-wa.5.1.land] SECOND LANDING RUN (bob-cli-wa.5.1.land, 2026-12-10): The approved first landing tale (plan 202612/book_overwrite_landing_repairs.md) ran 1h34m but FAILED in its commit finalizer ('dirty work vanished'): while checking whether a CLI failure reproduced on the clean tree it ran 'git stash' and was SIGTERMed before popping. Its full diff was found intact in this workspace as stash@{0} 'landingrepairs-tmp' (base 9f3c0f2c; create.rs, overwrite/book.rs, execute.rs, local.rs) and applied cleanly onto master 7f47361e (intervening commits 9f3c0f2c..7f47361e are capture-only, no overwrite consumer). The stash entry is kept as a backup. REVIEW FIXES BY THE LANDER: (1) owner edits followed the always-set staged replacement_title, so every real reconcile rewrote or added the owner alias, breaking identical-rerun byte stability and clobbering custom and (vN) aliases. Now apply_owner_edits reuses execute::rewrite_task_alias and rewrite_task_subtree: explicit -s only, and the alias changes only on a real title change (new OverlayInput.existing_title). (2) The hand-rolled consumer parser (percent decoding broke UTF-8; '../' basename guessing) was replaced by a probe through the canonical collect_done::repair_links_in_note_with grammar, which also catches [dependsOn::] tokens, after masking only regenerated spans and normalizing relative and percent-encoded targets. (3) build_link_rewrites skipped any file that already contained any #^prj link, and the coder's fallback mislabeled the source path; both were replaced by per-identity canonical repair records. (4) The per-span splice absorbed authored blank separators; spans now end at their last non-blank line, with an exact-bytes test. (5) Inline dependsOn is now compared exactly. (6) Any #chapter task without a provable identity now protects. (7) The 'relocated task->none' diff noise against a live-task baseline is gone. (8) A no-op task_anatomy block that only pretended to map anatomy was removed and the misleading test renamed. VERIFIED: 126 highlights_ref::overwrite lib tests, 751 highlights:: CLI tests, cargo fmt, the clippy gates, and just docs-check all pass. just check fails ONLY on ref_library::rename::book_rename_moves_the_project_pair_and_rewrites_chapter_ids, which also fails on clean master 7f47361e (checked in a separate worktree) and at its introducing commit 054ed7cc (bead bob-cli-wa.6). STILL OPEN EPIC WORK, proposed as a medium tale (sase_plan_book_overwrite_landing_finish.md): classic promotion does not yet map owner anatomy one level out (reqs to ## Tasks, drawers to H2s, notes to ## Notes); executor tests for a late consumer refusal and for owner status, reopen, and title edits; the 17-unit Audible consumer and preview acceptance plus a real identical rerun; Markdown and vault-note parity tests; closeout. FOLLOW-UP TRIAGE: re-read all four child notes; zero PROPOSED FOLLOW-UP entries, so none to accept or decline. New discovery: the rename CLI failure above, run through /sase_new_task. Task search and the 1-week sweep found no duplicate. It is causally owned by active epic bob-cli-wa (introduced by phase bob-cli-wa.6), so it was recorded as a DISCOVERED ISSUE note on bob-cli-wa and no task bead was created. The first lander's first-chapter fresh-stamp issue is already on bob-cli-wa. epic-symbols for bob-cli-wa.5.1 and bob-cli-wa.5: none. The justfile has no symvision recipe.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wa.5.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.5.1.land/README.md) | [bob-cli-wa.5.1](bob-cli-wa.5.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9014326`](https://github.com/bobs-org/bob-cli/commit/9014326a7f5d3020506a6173b1db643613f82d1e) | fix(highlights): harden book overwrite reconciliation and previews | [bob-cli-wa.5.1](bob-cli-wa.5.1.md) | 2026-12-10 08:14:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wa.5.1.1][1] | Need parent epic DECISIONS and prior phase remainder notes | 1 |
| read-by | [agent:bob-cli-wa.5.1.2--1][2] | Need the epic decisions and phase notes governing the assigned implementation | 1 |
| read-by | [agent:bob-cli-wa.5.1.3][3] | Need parent epic scope | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.5.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.5.1.2.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.5.1.3/README.md

<!-- sase:referenced-by:end -->
