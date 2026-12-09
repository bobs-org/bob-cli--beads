# Bead: bob-cli-w0.6 — Capture jobs and Keep file Audible books through the same route

[Bead Pages](../README.md) / [bob-cli-w0](README.md) / bob-cli-w0.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8k.plan.md) · **Assignee:** `bob-cli-w0.6` · **Size:** medium
**Created:** 2026-12-08 11:49:59 EST · **Closed:** 2026-12-08 18:31:16 EST
**Plan:** [202612/audible\_books\_route.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/audible_books_route.md)

## Description

audiobook_ingest: route admitted Audible book URLs from capture jobs and Keep through the dossier builder, with typed permanent refusals, quiet source store persistence, and the %l ignored hint.

## Notes

[2026-12-08T22:47:08Z · bob-cli-w0.6] PROPOSED FOLLOW-UP: just docs-check generated drift in docs/reference/glossary.md (#hide record-bullet text) pre-exists this phase and is unrelated to its diff; regenerate or triage separately -r record pre-existing docs drift found during verification

[2026-12-08T23:31:04Z · bob-cli-w0.6--1] PROPOSED FOLLOW-UP: just check -p bob-obsidian --lib fails on 2 record #hide tests (hide_is_accepted_only_as_a_whole_tag_on_record_note_lines at record.rs:613, record_hide_note_tags_are_not_task_type_spans_or_completions at record.rs:656); both fail identically on the clean stashed tree so pre-existing and unrelated to the w0.6 audiobook diff

[2026-12-08T23:31:16Z · bob-cli-w0.6--1] audiobook_ingest verified: 4 cli tests pass (ref_jobs_run_files_an_audible_book_through_the_dossier, ref_jobs_run_fails_an_audible_series_permanently, capture_audible_book_dry_run_shows_audiobook_route_hint, capture_audible_percent_listen_is_a_hint_and_plans_without_listen), gkeep_pull url_only_audible_share_note_files_a_books_reference passes, lib ingest unit audiobook_refusals_are_permanent_and_carry_the_create_hint passes; cargo fmt clean; epic-symbols clean; full just check fails only on 2 pre-existing record #hide lib tests that reproduce identically on the stashed clean tree (recorded as PROPOSED FOLLOW-UP)

## Dependencies

- **Blocks:** [bob-cli-w0.10](bob-cli-w0.10.md) ✓ · ⧖ 2026-12-08
- **Depends on:** [bob-cli-w0.5](bob-cli-w0.5.md) ✓ · ⧖ 2026-12-08

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w0.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w0.6.md) | [bob-cli-w0.6](bob-cli-w0.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`7e1de9f`](https://github.com/bobs-org/bob-cli/commit/7e1de9f5f5bbe32b115d906d3ff32c88129888fb) | feat(ref)!: file Audible books from capture and Keep | [bob-cli-w0.6](bob-cli-w0.6.md) | 2026-12-08 18:32:33 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w0.6--1][1] | Need phase scope after just check failure | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w0.6.md

<!-- sase:referenced-by:end -->
