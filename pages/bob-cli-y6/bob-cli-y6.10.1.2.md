# Bead: bob-cli-y6.10.1.2 — Capture closes stamp the draft minute

[Bead Pages](../README.md) / [bob-cli-y6.10.1](bob-cli-y6.10.1.md) / bob-cli-y6.10.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.10.md) · **Assignee:** `bob-cli-y6.10.1.2` · **Size:** medium
**Created:** 2026-12-15 05:08:23 EST · **Closed:** 2026-12-15 07:02:04 EST
**Plan:** [202612/rust\_close\_writers.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/rust_close_writers.md)

## Description

capture-close-minutes: pass the capture draft clock as the close minute for `!` completes, complete and cancel labels, Close Card / successor-offer / mail closes, and live Pomodoro closes, update every changed expectation and docs/capture.md, add exact-byte CLI tests, and bench capture before and after.

## Notes

[2026-12-15T12:01:44Z · bob-cli-y6.10.1.2] PROPOSED FOLLOW-UP: sized Pomodoro close stamps its Work Log at the sized session end, not the write instant — `2x!1` + `- 1 fixed it` at 19:42 on a 19:15 session writes `*2026-12-14 19:25* — fixed it` (capture_pomodoro_close passes close_now as work_log_at for sized closes), while the task now gets `[closed_at:: …T19:42]` (the draft minute, per this plan). decisions:task-log-entries-are-stamped-at-write says log stamps are the write instant and the past-recording path already passes the write time; decide whether sized closes should stamp the Work Log at the draft minute so the log and closed_at agree.

[2026-12-15T12:01:50Z · bob-cli-y6.10.1.2] PROPOSED FOLLOW-UP: corroborates bob-cli-s6 — native::highlights_ref::diagrams::tests::swap_replaces_local_svg_image_and_keeps_caption_width failed once in full `just check` (pandoc: doc.md withBinaryFile does not exist in the agent tmp dir), then passed 3/3 alone; unrelated to this phase (no highlights code touched).

[2026-12-15T12:02:04Z · bob-cli-y6.10.1.2] Capture closes now stamp the draft minute. DependencyContext carries the draft now; Some(now) at complete_existing_task (! completes, complete labels; root + embedded subtasks share one minute), both OfferCloseInput builders (Close Card/successor-offer Done and Cancel, blank-reason cancel included), relations_cancel TaskCancelInput (cancel labels; Cancel Log stamp agrees), and all six capture Pomodoro close sites via a new close_minute param on plan_pomodoro_close(_outcome/_for_entry) (sized closes stamp the draft minute, not the session end). Past recording stays None (past_pomodoro_closes=date_only); merges stay None for phase 3. Mail close has no own writer (digest hashes statuses), bob task relate inherits via capture. Verified: 36 capture CLI expectations updated to exact bytes (no loosening; pomodoro_past parity test now asserts recording date-only vs live stamped); new tests/cli/capture/close_minutes.rs (12 tests: ! with subtask, stale closed_at re-close, complete label, cancel label w/ and w/o log, Close Card done/cancel reason/blank, mail close confirmed a minute later, live x!1, sized 2x!, yesterday ledger date-only, recurring CloseLink descendant date-only, past recording date-only; dry==real JSON and no task_time_*/closed_at_on_open_task lints). just check: fmt+clippy green, all tests green except known flake bob-cli-s6 (passes 3/3 alone). just docs-check green. Docs: capture.md rule paragraph + byte examples, task-relations CL4 bytes (verified against binary), task-instants witness table + Rollout bullet. Bench (athena ~/bob, 7 runs, A/B base 5d567bb9 vs new) p50 ms: parse-plain 7.3->7.2, parse-typed 10.2->9.6, complete-bang 96.4->97.9, complete-star 101.3->100.2, complete-at 222.3->209.0, dry-run-plain 12.3->12.2, dry-run-routed 19.1->19.7, dry-run-typed 21.5->22.9, dry-run-start 16.5->17.2, dry-run-link 29.2->30.2, capture-related 329.6->335.8, capture-targets 220.8->218.0, parse-after-commit 7.4->7.3; all lanes within noise, identical bytes/rows. No Mac change: bob-mac-capture fixtures are pinned snapshots no CI compares with live bob.

## Dependencies

- **Depends on:** [bob-cli-y6.10.1.1](bob-cli-y6.10.1.1.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-y6.10.1.3](bob-cli-y6.10.1.3.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.10.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.2/README.md) | [bob-cli-y6.10.1.2](bob-cli-y6.10.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4d965c3`](https://github.com/bobs-org/bob-cli/commit/4d965c3f3a1d1700bb8d34846d4296b0b8ecb299) | feat(capture)!: stamp capture closes with the draft minute | [bob-cli-y6.10.1.2](bob-cli-y6.10.1.2.md) | 2026-12-15 07:03:14 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.10.1.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-y6.10.1.3][2] | Check what sibling phase 2 landed and notes | 1 |
| read-by | [agent:bob-cli-y6.10.1.land][3] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-y6.land][4] | Need grandchild phase notes to confirm follow-up triage | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md

<!-- sase:referenced-by:end -->
