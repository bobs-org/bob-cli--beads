# Bead: bob-cli-y6.9.1.3 — Ref create and book births

[Bead Pages](../README.md) / [bob-cli-y6.9.1](bob-cli-y6.9.1.md) / bob-cli-y6.9.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.9.md) · **Assignee:** `bob-cli-y6.9.1.3` · **Size:** medium
**Created:** 2026-12-15 00:50:21 EST · **Closed:** 2026-12-15 04:24:38 EST
**Plan:** [202612/rust\_birth\_writers.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/rust_birth_writers.md)

## Description

ref-book-births: carry one birth minute from `bob ref create` through SyncOptions to the reading-task birth insert and the book birth (`^prj` and first chapter), teach book overwrite to accept and carry a valid first-chapter created_at, and keep scans, drains, reopens, and promotions date-only.

## Notes

[2026-12-15T09:22:33Z · bob-cli-y6.9.1.3] SyncOptions.birth_minute classification: Some(one clock per run) only on the synchronous create pipeline: run_create CreateOptions, collection fresh + reread options, the web-article ClipOptions copy, meeting file_meeting, and bob prose snapshot reading copies (create_prose_reading_copy runs the create vault-note route with producer "bob ref create"); carried via CreateOptions -> finish_create_intake -> IntakeRequest -> IntakeSession::ingest -> SyncOptions -> PdfSyncPlan. None: bob ref scan/sync (mod.rs x2), scan_plan x2, scan_json, intake drain (DRAIN_PRODUCER) and scan_intake_only receipt, --listen attach (files an earlier queued capture), ingest_url (capture ref jobs + Keep), collection overwrite and attach options, rename x2, reference_mutation, overwrite/execute x2 (+tests), overwrite/book promotion (birth_minute None), book untouched reconciliation (carried chapter-1 minute, not the run clock), v1 plans, all tests. Reading insert stamps only when ReadingTaskKind::Birth; Reopen stays date-only. Verified: just check green (fmt, clippy, every test binary), just docs-check green.

[2026-12-15T09:22:37Z · bob-cli-y6.9.1.3] PROPOSED FOLLOW-UP: Decide whether capture ref-job and Keep URL reading-task births should carry a minute — the plan said a capture ref job worker "runs bob ref create", but the worker calls ingest_url directly after the capture moment, so this phase leaves those births date-only; the job file records the capture instant (created_at) if Bryan wants it threaded with a matching created date.

[2026-12-15T09:22:42Z · bob-cli-y6.9.1.3] PROPOSED FOLLOW-UP: capture-births doc gap — docs/reference/capture-syntax.md (lines ~218-647) and docs/index.md (~34-42) still show newly captured #task lines without [created_at::]; also src/native/capture_project_note.rs:1189 has a duplicated #[test] attribute (duplicate_macro_attributes warning) from b779151f.

[2026-12-15T09:24:38Z · bob-cli-y6.9.1.3] Closed by explicit `sase stitch create -B close` after create_commit landed 840f9e6a ("feat(ref): stamp bob ref create and book births with created_at"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-y6.9.1.3` if more work remains.

## Dependencies

- **Depends on:** [bob-cli-y6.9.1.1](bob-cli-y6.9.1.1.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.9.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.3/README.md) | [bob-cli-y6.9.1.3](bob-cli-y6.9.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`840f9e6`](https://github.com/bobs-org/bob-cli/commit/840f9e6ac6fa63b934970a277d1c32499bd3f49f) | feat(ref): stamp bob ref create and book births with created\_at | [bob-cli-y6.9.1.3](bob-cli-y6.9.1.3.md) | 2026-12-15 04:23:56 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.9.1.3][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-y6.9.1.land][2] | Need the child scope and notes | 2 |
| read-by | [agent:bob-cli-y6.land][3] | Need grandchild phase notes to confirm follow-up triage | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md

<!-- sase:referenced-by:end -->
