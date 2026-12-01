# Bead: bob-cli-sd.6.1.1 — Expose capture relation batch planning and guarded write inputs

[Bead Pages](../README.md) / [bob-cli-sd.6.1](bob-cli-sd.6.1.md) / bob-cli-sd.6.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-sd.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.6.md) · **Assignee:** `bob-cli-sd.6.1.1` · **Size:** medium
**Created:** 2026-12-01 11:39:49 EST · **Closed:** 2026-12-01 12:13:21 EST
**Plan:** [202612/task\_relate.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_relate.md)

## Description

bridge: add a narrow crate-internal adapter around capture's existing whole-batch relation and pull-in planning. Return the existing serialized relation rows, ordered staged files, and original read guards; bridge them to the shared task writer without changing planned bytes. Prove capture parity and stale-input refusal with focused tests. Do not register the public command yet.

## Notes

[2026-12-01T17:13:07Z · bob-cli-sd.6.1.1] ADAPTER API for bob-cli-sd.6.1.2: crate-internal capture::relation_gesture (re-exported from capture/mod.rs).

prepare_relation_gesture(RelationGestureRequest) -> Result<PreparedRelationGesture, RelationGestureError>
Request: vault, sources: &[String] locators, target, label: Option<&str>, preview, pull_in: Option<&str> (all/none/comma tokens).
Result: relation_updates/cancels/completes/merges as serialized capture item rows in authored order (already-closed cancel/complete filtered via capture serde); pull_in Value; warnings; human (relation lines + cancel/complete messages + moved/stayed + target caveats + merge.message; no capture success wrapper); changed_paths; WritePlan (structural_regrouping=false, exact capture postimages, scan_paths always populated).
encode_relation_draft(sources, target, label) builds @note+id ~note:id|label items, quoting via needs_quoting/escape_quoted_note and relation_label_quoted_form; never ||, !, Pomodoro :, bullets, templates. Empty/whitespace label omits |label. Id-less locators -> relate_missing_block_id. Illegal labels -> relate_invalid_label.
RelationGestureError::{MissingBlockId, InvalidLabel, StaleInput, Capture(CaptureError), Io}; is_retryable() for StaleInput and capture NoteChanged; code()/message()/extra() for the command envelope. Live mail-close without digest refuses via refuse_unconfirmed; preview succeeds. SuccessorSelection::None default; require_pull_in_choice is off. Does not write, lock, sync, or commit. Tests: native::capture::relation_gesture (18).

[2026-12-01T17:13:21Z · bob-cli-sd.6.1.1] Bridge adapter landed at src/native/capture/relation_gesture.rs (re-exported from capture/mod.rs). Encoder round-trips locators/labels; prepare_relation_gesture plans via plan_with_pull_in, serializes capture relation rows, and builds a WritePlan without writes. Verified: cargo test --lib native::capture::relation_gesture (18 passed) covering plain/relabel/unchanged, free and moving cancel/complete, merge, hidden moving label, already-closed serialize-away, mail-close preview vs live refuse, multi-source order, pull-in omitted/none/all/numbered/keyed/mixed/invalid, stale bytes and membership, same-note vs separate-note write order. cargo test --lib native::capture: 2318 passed, 0 failed. No public bob task relate command. No leftover --epic-symbol entries.

## Dependencies

- **Blocks:** [bob-cli-sd.6.1.2](bob-cli-sd.6.1.2.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.6.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.6.1.1.md) | [bob-cli-sd.6.1.1](bob-cli-sd.6.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`39fb71c`](https://github.com/bobs-org/bob-cli/commit/39fb71cb902ad04d7ef960cb2df1cca19957cbd5) | feat(capture): expose crate-internal relate planner adapter | [bob-cli-sd.6.1.1](bob-cli-sd.6.1.1.md) | 2026-12-01 12:45:13 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sd.6.1.1--1][1] | Confirm phase status after monitor recovery | 1 |
| read-by | [agent:bob-cli-sd.6.1.land--1][2] | nested landing close: inspect children and parent phase before close | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.6.1.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.6.1.land.md

<!-- sase:referenced-by:end -->
