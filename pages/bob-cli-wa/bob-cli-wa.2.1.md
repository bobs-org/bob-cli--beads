# Bead: bob-cli-wa.2.1 — Book project birth at the shared reference layer

[Bead Pages](../README.md) / [bob-cli-wa.2](bob-cli-wa.2.md) / bob-cli-wa.2.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wa.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.2.md) · **Assignee:** `bob-cli-wa.2.1.land`
**Created:** 2026-12-09 12:35:50 EST · **Closed:** 2026-12-09 19:11:38 EST
**Plan:** [202612/book\_project\_birth.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/book_project_birth.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/book_project_birth.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/book_project_birth.md

<!-- sase:links:end -->

## Description

Complete bob-cli-wa.2 so every new books reference uses one guarded birth plan for a settled book project, chained chapter tasks, a reference catalog, and stored outline, with durable authored-outline and whole-book choices across queued intake.

## Notes

[2026-12-09T23:27:15Z · bob-cli-wa.2.1.land] LANDER FOLLOW-UP TRIAGE: (1) bob-cli-wa.2.1.2 note #1 (just lint fails on inputs-phase dead code) - declined as a task: resolved in landing. The cli phase landed the -c consumers, so the lander removed the stale transitional allow(dead_code) attributes (books/request.rs x2, books/sources/mod.rs, books/sources/authored.rs inner allow added by cb89a291; books/schema.rs cfg_attr now that read_chapters_store consumes outline_from_chapters_file), plus the epic's redundant 'use serde_json' and three needless_borrow lint errors in tests/cli/highlights/book_birth.rs:572-574 (b0a191f8). just lint now exits 0 and cargo fmt --check is clean. (2) bob-cli-wa.2.1.4 note #1 (two capture CLI tests plus fmt/clippy skew on the base) - declined: no longer reproduces at HEAD b0a191f8. capture::record::record_clip_menu_and_parse_expose_record_anchors passes; capture::complete_task_types::lead_stays_off_record_routes was deleted by dec0b1c8; fmt and clippy are clean. (3) Lander-discovered: just docs-check lint fails on configuration.md 6031/6000 and json-outputs.md 6042/6000. Not caused by this epic. count_words attributes both to 2aec368b (bob-cli-we.2), so a DISCOVERED ISSUE note went on active epic bob-cli-we and a +1 on existing task bob-cli-s2.

[2026-12-10T00:11:38Z · bob-cli-wa.2.1.land] Landing remediation verified: Defect1 catalog links now emit [[book_<stem>#^ch-..]] with no [[#^ch- dangling; Defect2 births settled via production SettleContext plus [id::]/[dependsOn::] and #prj_is_blocked tags (reconcile dry-run JSON empty for grouped_task_sections, dependency_projection_updates, blocks_line_updates, prj_is_blocked_tags_added/stripped, marked_blocked, unblocked, minted_dependent_block_ids; projects sync dry-run clean) for area and blocked-project parents; Defect3 honor: authored 1-40 chapters confident, empty/over-cap refuses exit2 before writes; Defect4 pending intent survives execute_book_birth and clears only after verified per-PDF birth via shared executor (intake backstop kept). Tests: cargo test --lib native::books (50 ok), highlights_ref (1456 ok), cargo test --test cli highlights:: (741 ok) incl 5 new book_birth CLI tests + pending_survives unit + plan unit assertions; cargo fmt clean; just lint ok; just docs-gen ok; just docs-check only known json-outputs budget error (6005/6000), highlights-create under cap. Land agent prior triage: removed stale dead_code allows, fixed needless_borrow lints; just lint and cargo fmt pass.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wa.2.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.2.1.land.md) | [bob-cli-wa.2.1](bob-cli-wa.2.1.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e14edbf`](https://github.com/bobs-org/bob-cli/commit/e14edbf75a185eb59925ad0c6d4cc0e3e48cbd35) | chore(books): drop transitional dead-code allows after book birth landed | [bob-cli-wa.2.1](bob-cli-wa.2.1.md) | 2026-12-09 18:30:07 EST |
| bob-cli | [`ee390ec`](https://github.com/bobs-org/bob-cli/commit/ee390ecd1462a4cce3ca4d13c13a1ce8fa436ae6) | fix(books)!: settle book births under authored-confidence honor branch | [bob-cli-wa.2.1](bob-cli-wa.2.1.md) | 2026-12-09 19:14:53 EST |
| bob-cli--plans | [`bob-cli--plans@5b13199`](https://github.com/bobs-org/bob-cli--plans/commit/5b13199e7b303ec211b252d89a05bb75a957082b) | docs(plans): record approved book\_project\_birth plan status | [bob-cli-wa.2.1](bob-cli-wa.2.1.md) | 2026-12-09 19:15:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wa.2.1.land][1] | Need the epic scope, children, and linked plan file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.2.1.land.md

<!-- sase:referenced-by:end -->
