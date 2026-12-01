# Bead: bob-cli-sd.5.1.3 — Add note-local moving-close completion estimates

[Bead Pages](../README.md) / [bob-cli-sd.5.1](bob-cli-sd.5.1.md) / bob-cli-sd.5.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-sd.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.5.md) · **Assignee:** `bob-cli-sd.5.1.3` · **Size:** small
**Created:** 2026-12-01 07:08:53 EST · **Closed:** 2026-12-01 08:25:18 EST
**Plan:** [202612/capture\_moving\_closes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_moving_closes.md)

## Description

estimate: add optional dependents_estimate and the bob-authored consequence suffix to cancel and complete completion verdicts using only the source BLOCKS line.

## Notes

[2026-12-01T12:25:33Z · bob-cli-sd.5.1.3] Implemented note-local dependents_estimate on relation_cancel/relation_complete from S's accepted BLOCKS line minus T. Suffix · ⛓ moves {k} dependent(s) to “{T}” only on actionable closes with k>=1. Typed moving label only; hidden labels still estimate; inverse/nonmoving omit the field. Verified: cargo test --lib -- capture_complete::tests::relations capture_complete::cancel::estimate_copy_tests (31 passed). No --epic-symbol leftovers.

[2026-12-01T13:25:18Z · bob-cli-sd.5.1.3] Re-implemented (prior run's work never landed: its just check failed on clippy::collapsible_if and its successor ended without committing). New capture_complete/dependents_estimate.rs shared by cancel.rs and complete.rs: optional dependents_estimate on relation_cancel/relation_complete = distinct identities on S's first accepted BLOCKS direct child (parsed from the source bytes read_task_source already loaded; same-note links resolve to S's note; bare/qualified/.md spellings dedupe by Obsidian basename) minus T (~ token target, ~~ existing owner; new owners subtract nothing). Present (incl. 0) only for an actionable cancels/completes verdict through a typed label whose own effect matches and is dependents: move; free, partial, inverse-hint, already_closed, recurring, and new_task cues omit it and keep their copy. Suffix ' · ⛓ moves {k} dependent(s) to “{T}”' only when k>=1, checked against vectors.json MD-P8/MD-P9. No planner call, no vault scan: test-only cue read counter proves free vs moving drafts both read exactly 2 notes; stale-projection test (nonexistent dependents counted, unlisted real dependent not) proves note-local behavior. Verified: cargo test --lib capture_complete:: (238 passed) and full just check exit 0 (8573 lib tests). Note for acceptance: capture-complete --help and docs MD6/MD7 status lines still say contract-only/omit dependents_estimate; docs left to the acceptance phase per plan.

## Dependencies

- **Blocks:** [bob-cli-sd.5.1.4](bob-cli-sd.5.1.4.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.5.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.5.1.3/README.md) | [bob-cli-sd.5.1.3](bob-cli-sd.5.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9dae9e6`](https://github.com/bobs-org/bob-cli/commit/9dae9e68cea119d6aeb92e99bb4f3e912d3cfcd4) | feat(capture-complete): estimate dependents moved by moving close labels | [bob-cli-sd.5.1.3](bob-cli-sd.5.1.3.md) | 2026-12-01 08:26:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sd.5.1.3][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.5.1.3.md

<!-- sase:referenced-by:end -->
