# Bead: bob-cli-sd.4.1.1 — Extract the dependency move core without changing merge

[Bead Pages](../README.md) / [bob-cli-sd.4.1](bob-cli-sd.4.1.md) / bob-cli-sd.4.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-sd.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.4.md) · **Assignee:** `bob-cli-sd.4.1.1` · **Size:** medium
**Created:** 2026-11-30 14:09:29 EST · **Closed:** 2026-11-30 18:56:19 EST
**Plan:** [202611/shared\_dependent\_move\_planner.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/shared_dependent_move_planner.md)

## Description

extract: extract shared dependency discovery, graph checks, rewrites, mirrors, id stamping, and plain-link absorption from task_merge; preserve merge output and refusal behavior with a byte-exact regression fixture.

## Notes

[2026-11-30T23:55:50Z · bob-cli-sd.4.1.1] Extract landed. Shared interface: src/native/dependent_moves/ with plan_dependent_moves(staged, MoveRequest { sources, targets }, MoveContext { task_settings, note_index }, MovePolicy). Merge uses MovePolicy::MERGE (Refuse/Refuse/false). Absorption stays a separate absorb_plain_links_between call after source provenance (MG21); attribution uses dependent_waits_on on the original snapshot. Re-exports: find_open_dependents, resolve_dependency_identity, remove_blocks_entry, CyclePolicy, MissingIdPolicy, MoveError, DependentMovePlan. Stay/Mint variants carry #[allow(dead_code)] until bob-cli-sd.4.1.2 constructs them; no Justfile --epic-symbol. Byte-exact fixture tests/fixtures/task_merge/dependent_move_extract.json plus cargo test --lib dependent_moves (2) and --lib task_merge (68, including MG5/MG7/MG9/MG21/idless/section/unchanged). No memory edits.

[2026-11-30T23:56:19Z · bob-cli-sd.4.1.1] Extracted src/native/dependent_moves/ (plan_dependent_moves MERGE=Refuse/Refuse/false; absorb_plain_links_between after provenance). Byte-exact tests/fixtures/task_merge/dependent_move_extract.json. cargo test --lib dependent_moves (2) and --lib task_merge (68, MG5/MG7/MG9/MG21/idless/section/unchanged). clippy --lib -D unused; cargo fmt --check. epic-symbols: none. Stay/Mint #[allow(dead_code)] for 4.1.2.

[2026-12-01T00:07:06Z · bob-cli-sd.4.1.1--1] Gate repair: just check failed on pre-existing unused import std::collections::BTreeSet in src/native/task_dependencies/moved_tests.rs (same error on master CI since a5493a3a). Removed the unused import so clippy -D unused can pass. Extract behavior unchanged.

## Dependencies

- **Blocks:** [bob-cli-sd.4.1.2](bob-cli-sd.4.1.2.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.4.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.4.1.1.md) | [bob-cli-sd.4.1.1](bob-cli-sd.4.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`7266182`](https://github.com/bobs-org/bob-cli/commit/72661824c4e98edb5d55e32e84ae38dda3bfd02b) | refactor(task-merge): extract shared dependent-move planner | [bob-cli-sd.4.1.1](bob-cli-sd.4.1.1.md) | 2026-11-30 19:38:26 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sd.4.1.1--2][1] | Confirm assigned bead status before close vs keep on host completion | 1 |
| read-by | [agent:bob-cli-sd.4.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.4.1.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.4.1.land.md

<!-- sase:referenced-by:end -->
