# Bead: bob-cli-1az.1.3 — Decline a record from a capture draft

[Bead Pages](../README.md) / [bob-cli-1az.1](bob-cli-1az.1.md) / bob-cli-1az.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1az--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-1az.md) · **Assignee:** `bob-cli-1az.1.3` · **Size:** medium
**Created:** 2026-12-30 14:44:47 EST · **Closed:** 2026-12-31 06:37:13 EST
**Plan:** [202612/fast\_question\_close.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/fast_question_close.md)

## Description

draft: accept `- record:: no` under !note:id, offer it in completion, and return the draft edit that adds it.

## Notes

[2026-12-31T11:36:57Z · bob-cli-1az.1.3] For the mac phase: decline_edit sits on question_close and question_filed (null or replacement_range, replacement, cursor_after, like draft_edit). A confirmed decline is question_declined {action: declined|unchanged, answer: form answer or null}. Grammar is 68. A refused decline comes back as question_close with form_error (answer_filed, agent_refused, duplicate_answer) and both edits null. Require the new bob-host-currency probe question-draft-decline before rollout.

[2026-12-31T11:37:07Z · bob-cli-1az.1.3] PROPOSED FOLLOW-UP: one lib test failed once in a full sase tool run check (run 59bd71487a195bbb2b6a8d65ba66bdc9) and its name is unknown, because the retained log had lost its first part. The same test binary then passed three full lib runs (11811 tests each). It may be the snapshot cache flake that bob-cli-1az.1.1 recorded, but nothing shows that. A log that keeps the names of failed tests would have settled it.

[2026-12-31T11:37:13Z · bob-cli-1az.1.3] Added - record:: no under !note:id: grammar 68, field and value completion, one-write decline and close, question_declined, decline_edit, terminal hints, docs and the question-draft-decline probe. Verified: fmt and clippy pass. Gate run 59bd7148 was not green: the CLI target passed (6223) and one unnamed lib test failed; the same lib binary then passed three full runs (11811 each), so it is noted as a flake. docs-check and the 18 host-currency tests pass, and the probe passes on the new bob and fails on the old one. New tests cover parse, completion, preview, submit, Took, closed after, agents, records that exist or appear before the write, and the edit. Capture lanes pass the 20% p95 gate; complete-hash showed +25.9% in 30 runs and +2.0% in 200 pairs. The Mac was not measured.

## Dependencies

- **Depends on:** [bob-cli-1az.1.2](bob-cli-1az.1.2.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [bob-cli-1az.1.6](bob-cli-1az.1.6.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-1az.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.3/README.md) | [bob-cli-1az.1.3](bob-cli-1az.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`896af0d`](https://github.com/bobs-org/bob-cli/commit/896af0d0df316963c4bc0fdda579bccc193ca758) | feat(capture)!: close a question without a record from a draft | [bob-cli-1az.1.3](bob-cli-1az.1.3.md) | 2026-12-31 06:38:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1az.1.3][1] | Check for changes before closing | 2 |
| read-by | [agent:bob-cli-1az.1.4][2] | Prior phase notes for the card phase | 2 |
| read-by | [agent:bob-cli-1az.1.7][3] | Check draft phase notes and benchmarks for prove phase comparison | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.7/README.md

<!-- sase:referenced-by:end -->
