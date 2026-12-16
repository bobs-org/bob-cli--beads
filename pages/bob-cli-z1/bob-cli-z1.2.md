# Bead: bob-cli-z1.2 — Req-mode resolver, gate, vectors, and docs

[Bead Pages](../README.md) / [bob-cli-z1](README.md) / bob-cli-z1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9f.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9f.plan.md) · **Assignee:** `bob-cli-z1.2` · **Size:** medium
**Created:** 2026-12-15 13:16:31 EST · **Closed:** 2026-12-15 15:32:47 EST
**Plan:** [202612/req\_birth\_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/req_birth_minutes.md)

## Description

req-birth-contract: add the req birth-minute resolver, placer, gate, and effective-reference helper in Rust, shared vectors, ReqNode.created_at, and the contract docs; no writer emits yet.

## Notes

[2026-12-15T20:32:25Z · bob-cli-z1.2] Landed for later phases: src/native/req_instants.rs exposes req_birth(line) -> Result<Option<NaiveDateTime>, ReqBirthIssue> (codes req_time_duplicate|malformed|misplaced|with_created|with_closed_at, rule order in docs/task-instants.md#requirement-validity), req_birth_in_text, peel_req_birth, place_req_birth/remove_req_birth (preserve one \n or \r\n), req_birth_stamp(head, M, R, owner_recurring, in_creation_session) (head may include its subtree; only line 1 is gated), req_reference_minute(forest, owner_birth, parent: Option<req line>) and req_effective_birth (recursive: own field, else parent effective, else owner created_at). task_instants::is_recurring_line and note_stamp::is_birth_minute are shared. ReqNode.created_at holds the valid minute; ReqNode.text still carries the field and task_reqs::req_key_text peels anchor -> field -> note lead. Bracket form only: (created_at:: …) is req_time_malformed; a field after a ^anchor token is req_time_misplaced. Vectors: tests/fixtures/req_instants/vectors.json (RI1-37, RP1-24, RR1-6, RK1-12, RF1-9, RG1-24) plus NS37 (note under a stamped req belongs to the owner task) in tests/fixtures/note_stamp/vectors.json — the plugin twins must copy both byte for byte.

[2026-12-15T20:32:33Z · bob-cli-z1.2] PROPOSED FOLLOW-UP: Flaky highlights_ref::queued_names::tests::one_stem_is_named_by_one_print_at_a_time — corroborates the bob-cli-z1.1 note: failed once in full `just test` (name_busy on the final lock_waiting "free again once the first print installs" at queued_names.rs:134) and passed 5/5 in isolation on the same tree; unrelated to req birth minutes.

[2026-12-15T20:32:47Z · bob-cli-z1.2] Added src/native/req_instants.rs (req-mode created_at resolver with 5 issue codes, place/remove, write gate req_birth_stamp, req_reference_minute/req_effective_birth), ReqNode.created_at, and req_key_text peeling anchor -> valid field -> note lead; no writer emits yet. Shared vectors tests/fixtures/req_instants/vectors.json (112 cases: RI/RP/RR/RK/RF/RG covering validity, masking incl. fences/quotes, anchor placement, structural-parent inheritance, gate rows, CRLF, emoji, depth 16/17, idempotence) + README, NS37 appended. Docs: task-instants.md Requirements section + Never on shrunk by one role, task-requirements.md §1 may-have + carry key text, task-dependencies.md §12.25 semantic_text, date-marks.md Requirement marks + repair-flag exemption. Verified: cargo fmt --check, just lint (clippy gate) clean, cargo test --lib req_instants/task_reqs/note_stamp/task_instants/task_complete/task_split/task_block_layout green, full just test 16005 passed with 1 known flake (queued_names, passes 5/5 isolated; recorded as PROPOSED FOLLOW-UP), just docs-check passed.

## Dependencies

- **Depends on:** [bob-cli-z1.1](bob-cli-z1.1.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-z1.3](bob-cli-z1.3.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-z1.4](bob-cli-z1.4.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-z1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.2/README.md) | [bob-cli-z1.2](bob-cli-z1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f503e0b`](https://github.com/bobs-org/bob-cli/commit/f503e0b7d78c1a956c5604817d41c3127e1ec6f7) | feat(reqs): add the req birth-minute resolver, placer, gate, and shared vectors | [bob-cli-z1.2](bob-cli-z1.2.md) | 2026-12-15 15:33:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z1.1][1] | Check sibling phase status since it shows in progress | 1 |
| read-by | [agent:bob-cli-z1.2][2] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-z1.3][3] | check notes for prior work and predecessor phase notes | 1 |
| read-by | [agent:bob-cli-z1.5][4] | Check sibling phase notes and status | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.5/README.md

<!-- sase:referenced-by:end -->
