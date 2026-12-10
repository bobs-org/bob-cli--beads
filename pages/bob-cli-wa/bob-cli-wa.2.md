# Bead: bob-cli-wa.2 — Phase birth: book project birth at the shared layer

[Bead Pages](../README.md) / [bob-cli-wa](README.md) / bob-cli-wa.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6c.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6c.plan.md) · **Assignee:** `bob-cli-wa.2` · **Size:** large
**Created:** 2026-12-09 11:13:06 EST · **Closed:** 2026-12-09 19:11:38 EST
**Plan:** [202612/books\_as\_chaptered\_projects.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/books_as_chaptered_projects.md)

## Description

birth: every books reference is born with a settled book_<id> project, chained #chapter tasks, the ref note Chapters catalog, chapters.json, and -c / -W flags.

## Notes

[2026-12-10T00:12:56Z · bob-cli-wa.2.1.land] Downstream handoff (birth work complete, verified in bob-cli-wa.2.1 landing): Request/selection books::{BookBirthRequest, BookBirthSelection, BookSourceKind, select_source}. Pending intent books::pending::{BookBirthIdentity, read_pending, write_pending, remove_pending} at bob_cli_state_dir()/ref/book-birth/<vault-key>/<pdf-key>.json keyed by canonical vault, ref type/stem, full PDF SHA-256; adapters highlights_ref::book_birth::{persist_pending_intent, clear_pending_intent}. Chapter store books::store::{plan_chapters_store, write_chapters_store, read_chapters_store} at .bob/ref-sources/books/<stem>--<sha12>/chapters.json; books::schema::outline_from_chapters_file preserves stored IDs. source_chapters derived field in highlights_ref::model with role in props/roles.rs. Catalog ownership books::plan::{book_chapters_span, strip_book_chapters_for_prose, render_book_chapters_region(book_stem,..), BOOK_CHAPTERS_HEADING, BOOK_CHAPTERS_CALLOUT} — catalog links name book_<stem>#^ch-... Planning books::plan::{plan_book_birth, BookBirthPlan, BookBirthPlanInput, plan_parent_catalog_for_birth} + projects::plan_parent_catalog_for_child; planner stamps [id::]/[dependsOn::] via set_task_fields and #prj_is_blocked via normalize_prj_is_blocked_tag, vault-free; settling via SettleContext in highlights_ref::book_birth::settle_birth_plan used by overlay and preview. Execution highlights_ref::book_birth::{overlay_book_birth, execute_book_birth, preview_book_birth_for_create} + ReadingTaskAction::BookBirth; pending clears only after verified per-PDF birth in shared executor. Overwrite boundary for bob-cli-wa.5: OverwriteRequest.book_birth carries typed choice; every overwrite path refuses -c/-W until promotion lands. -r Record birth-phase downstream handoff required by epic plan completion section

## Dependencies

- **Depends on:** [bob-cli-wa.1](bob-cli-wa.1.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-wa.3](bob-cli-wa.3.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-wa.4](bob-cli-wa.4.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-wa.5](bob-cli-wa.5.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-wa.6](bob-cli-wa.6.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wa.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.2.md) | [bob-cli-wa.2](bob-cli-wa.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wa.8][1] | Need shipped behavior and close notes of sibling phases to document books contract accurately | 1 |
| read-by | [agent:bob-cli-wa.9][2] | Need shipped behavior and close notes of sibling phases to verify live in the vault | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.8/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.9/README.md

<!-- sase:referenced-by:end -->
