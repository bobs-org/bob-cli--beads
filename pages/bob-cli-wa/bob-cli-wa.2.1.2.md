# Bead: bob-cli-wa.2.1.2 — Settled book project and reference catalog planning

[Bead Pages](../README.md) / [bob-cli-wa.2.1](bob-cli-wa.2.1.md) / bob-cli-wa.2.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wa.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.2.md) · **Assignee:** `bob-cli-wa.2.1.2` · **Size:** medium
**Created:** 2026-12-09 12:35:50 EST · **Closed:** 2026-12-09 13:40:47 EST
**Plan:** [202612/book\_project\_birth.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/book_project_birth.md)

## Description

shape: build a pure BookBirthPlan with the project, chapter chain, parent catalog, reference embed and Chapters region, and source_chapters metadata; share the parent catalog planner with capture and exclude generated chapters from prose.

## Notes

[2026-12-09T18:40:38Z · bob-cli-wa.2.1.2] PROPOSED FOLLOW-UP: just lint fails on pre-existing inputs-phase dead code (request.rs authored/other, sources/authored.rs parse_*), untouched by shape phase; needs execute-phase consumers or transitional allows

[2026-12-09T18:40:47Z · bob-cli-wa.2.1.2] Shape phase done: pure BookBirthPlan (src/native/books/plan.rs, 11 tests) with book_<id>.md project, flat #chapter chain with canonical Depends-On/BLOCKS, shared parent-catalog planner (projects::plan_parent_catalog_for_child, capture rewired), Chapters owned-span exclusion in region.rs/overwrite.rs, and derived source_chapters in pipeline metadata + props roles. Verified: books::plan 11 ok, projects 85 ok, capture 553 ok, highlights_ref 1435 ok, props 76 ok, ref_library 111 ok, fmt clean; just lint fails only on pre-existing inputs-phase dead code (recorded as follow-up). No epic-symbols remain.

## Dependencies

- **Depends on:** [bob-cli-wa.2.1.1](bob-cli-wa.2.1.1.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-wa.2.1.3](bob-cli-wa.2.1.3.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wa.2.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.2.1.2/README.md) | [bob-cli-wa.2.1.2](bob-cli-wa.2.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f757172`](https://github.com/bobs-org/bob-cli/commit/f75717219104cdff2b5040460cb476473c3a17f7) | feat(books): add settled book birth plan and reference catalog | [bob-cli-wa.2.1.2](bob-cli-wa.2.1.2.md) | 2026-12-09 13:42:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wa.2.1.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-wa.2.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.2.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.2.1.land.md

<!-- sase:referenced-by:end -->
