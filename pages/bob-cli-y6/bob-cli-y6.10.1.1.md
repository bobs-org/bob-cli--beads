# Bead: bob-cli-y6.10.1.1 — Close-pair minute, reopen strips, and engine plumbing

[Bead Pages](../README.md) / [bob-cli-y6.10.1](bob-cli-y6.10.1.md) / bob-cli-y6.10.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.10.md) · **Assignee:** `bob-cli-y6.10.1.1` · **Size:** medium
**Created:** 2026-12-15 05:08:23 EST · **Closed:** 2026-12-15 06:05:04 EST
**Plan:** [202612/rust\_close\_writers.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/rust_close_writers.md)

## Description

close-pair-minute: make the task_close_fields pair helper strip every closed_at on every set and clear and place a witnessed minute behind the witness gates, give every close engine an explicit Option close minute with every caller passing None, fix the PDF dirty guard for a closed_at left of #hide, and correct the witness table.

## Notes

[2026-12-15T11:05:04Z · bob-cli-y6.10.1.1] close-pair-minute landed (uncommitted at close; committed by this turn's finalizer as feat(tasks)). Helper: set_close / insert_close_at strip every closed_at, write the family date bytes, then place a witnessed minute via place_instant only when minute.date()==close date and the line is not recurring (resolver refusals stay date-only); every clear strips closed_at; debug_assert removed; trailing newline kept. Goldens: all 15 bob-plugins minute_cases/minute_clears whose family matches copied verbatim and pass byte-for-byte; Rust-only pins for Cancel upsert vs JS re-append, Done-after-Cancelled (keeps [cancelled::], suffix double space), insert/stamp with stale minute, clear_close_fields, clear_close_if_dated equal/unequal. No unexplained parity difference. Plumbing: complete_task_tree/complete_embedded_trees/TreeWork, OfferCloseInput (done/cancel roots + recover_for_single_close), edit_source/edit_source_create_log + TaskCancelInput, CascadeInput + cancel_pre_edit, MergeContext (both retirement cancels), plan_pomodoro_close_for_entry_at + ClosePlanner all take Option<NaiveDateTime>; every production caller passes None (pomodoro_past None per past_pomodoro_closes=date_only; 'Not stamped yet' comments mark the phase-2/3 switch sites in plan_pomodoro_close_for_entry, projects/gesture.rs, sync_engine.rs). Reconstruction comments at settle, gcal plan/refile/lifecycle, highlights note, ref_tasks born-closed + stamp_close_date_any_id (ref_scan_flips=date_only). Reopen strip tests: task restore -r (+ no-reopen keeps), gmail reopen plan, gcal refile reopen_row, CLI bob projects reopen round trip (^prj + cascade restore). PDF guard: failing test confirmed first, then fixed to drop one self-contained closed_at anywhere earlier on the same line; the old 'detached minute is an edit' assertion flipped per plan, bare-minute-without-date still an edit. Docs: task-instants placement paragraph, witness table (repeat row, settle + reading-task sync under reconstructions, gcal reopen), Rust surfaces; restore -r help + task-archive.md; docs-gen run. Gates: just check exit 0 (15887 passed, 0 failed), just docs-check passed; no tests/fixtures, Cargo.toml, or CHANGELOG changes.

## Dependencies

- **Blocks:** [bob-cli-y6.10.1.2](bob-cli-y6.10.1.2.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.10.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.1/README.md) | [bob-cli-y6.10.1.1](bob-cli-y6.10.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`5d567bb`](https://github.com/bobs-org/bob-cli/commit/5d567bb966e1803fadfd4cdeefd3bda123d1d985) | feat(tasks): place witnessed closed\_at minutes in the close-field pair | [bob-cli-y6.10.1.1](bob-cli-y6.10.1.1.md) | 2026-12-15 06:06:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.10.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-y6.10.1.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-y6.land][3] | Need grandchild phase notes to confirm follow-up triage | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md

<!-- sase:referenced-by:end -->
