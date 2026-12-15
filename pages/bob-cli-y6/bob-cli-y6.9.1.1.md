# Bead: bob-cli-y6.9.1.1 — Birth helper and capture births

[Bead Pages](../README.md) / [bob-cli-y6.9.1](bob-cli-y6.9.1.md) / bob-cli-y6.9.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.9.md) · **Assignee:** `bob-cli-y6.9.1.1` · **Size:** medium
**Created:** 2026-12-15 00:50:20 EST · **Closed:** 2026-12-15 03:03:00 EST
**Plan:** [202612/rust\_birth\_writers.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/rust_birth_writers.md)

## Description

capture-births: add the task_instants birth-stamp helper, give the format_task_line family an explicit Option birth minute, stamp capture and project-note births from the draft clock (gmail and Keep pass None for now), update docs/capture.md and every affected expectation, and bench capture before and after.

## Notes

[2026-12-15T08:02:17Z · bob-cli-y6.9.1.1] Capture bench (athena, ~/bob, warm, 15 runs, base 8e9839b5 release vs this change), p50 ms base -> new: dry-run-plain 11.1->11.9 (+6.8%), dry-run-routed 18.9->19.5 (+2.9%), dry-run-typed 27.7->28.5 (+2.9%), dry-run-link 36.0->35.6 (-1.0%), dry-run-start 16.5->16.8 (+1.7%), parse-plain 7.3->7.2, capture-related 325.7->331.3 (+1.7%); every other lane within +-4.5%. Worst lane +6.8%, all far inside the 150 ms preview budget. hyperfine with matched cache state: base 11.3 ms, stamp short-circuited 11.3 ms, real stamp 11.7 ms, so the stamp costs ~0.4 ms per dry run.

[2026-12-15T08:02:22Z · bob-cli-y6.9.1.1] PROPOSED FOLLOW-UP: bench_capture A/B is noisy at the default 5 runs — the first base-vs-new run reported dry-run-plain +34.6% and untouched parse/rewrite lanes +10%, which vanished at 15-25 runs and with hyperfine under matched cache state; interleave binaries per sample or raise default runs for A/B so a latency gate does not trip on noise.

[2026-12-15T08:02:27Z · bob-cli-y6.9.1.1] PROPOSED FOLLOW-UP: drop the duplicated #[test] attribute on capture_project_note.rs managed_log_shaped_bullets_are_not_special_cased — pre-existing on 8e9839b5; it runs the test twice and emits a duplicate_macro_attributes warning.

[2026-12-15T08:03:00Z · bob-cli-y6.9.1.1] capture-births done. Added task_instants::stamp_birth (None/refusal/authored created_at return the line unchanged; one trailing \n or \r\n kept) with unit tests; format_task_line / format_pomodoro_task_line take birth: Option<NaiveDateTime> after created and build through one format_task_line_with_status helper (the two inline %f copies and format_task_with_block_id_line folded in, byte-identical). Capture Task/TaskWithBlockId/Pomodoro births and the queued ref fallback line pass Some(draft now) (plan_ref_item now takes now); gmail passes None; gkeep passes None until split-keep-births. Project-note residents stamp only when Bob appends created; ^prj, placeholder, and authored created stay date-only. New tests/cli/capture/birth_minutes.rs (16 cases: plain, %p+%s, ^id, :, *, ~~, &, %z, %f/%f0, %o, #type, project-blocked [?], merge-in, repeat, authored created, never-on bullets/sub-bullets/drawers/reqs/notes, project note, ref fallback) asserts exact bytes, dry-run JSON == real JSON, and no task_time_* lints from bob freshness list. Updated ~90 capture expectations (unit + CLI); trailing tags (#agent, #off) correctly put the companion left of the tag. Docs: capture.md new-task rule and every newly-captured example, task-instants.md stamp_birth + first Rollout bullet, regenerated docs/assets/media/cli/capture.svg. Gates: just check exit 0 (15816 tests passed, 0 failed), just docs-check passed. Bench: worst lane dry-run-plain +6.8% (11.1->11.9 ms), all lanes within budget; see notes. No Mac Capture change needed (no live-byte fixture found). Commit: feat(capture)!: stamp capture births with created_at.

## Dependencies

- **Blocks:** [bob-cli-y6.9.1.2](bob-cli-y6.9.1.2.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-y6.9.1.3](bob-cli-y6.9.1.3.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.9.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.1/README.md) | [bob-cli-y6.9.1.1](bob-cli-y6.9.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b779151`](https://github.com/bobs-org/bob-cli/commit/b779151f8312a181a7be48ca1d71298d74c29cb3) | feat(capture)!: stamp capture births with created\_at | [bob-cli-y6.9.1.1](bob-cli-y6.9.1.1.md) | 2026-12-15 03:20:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.9.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-y6.9.1.2][2] | Check earlier phase notes | 1 |
| read-by | [agent:bob-cli-y6.9.1.3][3] | See what the birth helper phase landed | 1 |
| read-by | [agent:bob-cli-y6.9.1.land][4] | Need the child scope and notes | 2 |
| read-by | [agent:bob-cli-y6.land][5] | Need grandchild phase notes to confirm follow-up triage | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md

<!-- sase:referenced-by:end -->
