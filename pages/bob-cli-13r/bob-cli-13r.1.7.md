# Bead: bob-cli-13r.1.7 — Answer and close a question from a capture draft

[Bead Pages](../README.md) / [bob-cli-13r.1](bob-cli-13r.1.md) / bob-cli-13r.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13r.plan.md) · **Assignee:** `bob-cli-13r.1.7` · **Size:** medium
**Created:** 2026-12-22 20:33:26 EST · **Closed:** 2026-12-23 05:20:15 EST
**Plan:** [202612/question\_tasks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_tasks.md)

## Description

capture-answer: accept answer, topic and detail bullets under a question toggle, complete them, and return the edit that adds missing ones.

## Notes

[2026-12-23T10:20:02Z · bob-cli-13r.1.7] PROPOSED FOLLOW-UP: `just lint` fails on the clean base (d9e410f80, still on origin/master a82656811): src/native/vault_block_merge/mod.rs:56 re-exports `Neighbors`, which nothing outside find.rs uses, so `-D unused` refuses it. This phase did not touch that file. Epic bob-cli-13q.1 already has a note on it. With that one lint allowed, clippy passes for everything else.

[2026-12-23T10:20:08Z · bob-cli-13r.1.7] HAND-OFF for the mac-draft and turn-on phases. Contract: docs/questions.md, section "Answering in a draft". Dry-run JSON: `question_close.draft_edit` = {replacement_range: {start, end}, replacement, cursor_after} (UTF-8 byte offsets; null unless exactly one question misses something and a `!note:id` item of the draft finishes it). `question_filed` = {action: filed|updated|unchanged, form} on dry and real runs once the answer files. capture-parse keeps mode `task_complete`, adds record_field_key/record_field_value spans and the `invalid_question_answer` diagnostic. capture-complete reuses `record_field` and `record_value` with `record.type` = the album noun. Grammar is 58. The edit changes what the draft says, so apply it only when the person asks.

[2026-12-23T10:20:15Z · bob-cli-13r.1.7] One draft files a question's answer and finishes it in one write. Verified on scratch vaults only: the answered draft leaves every note byte-identical to `bob questions file` followed by `!note:id`; the returned edit applied to `!dev:port` and filled in gives the same result; topic only, replaced answer, new quoted topic, taken filename, -T, other items in the draft, CRLF, a second answer refused, an agent refused, and an already-Done question. Ordinary tasks and the off state keep the old refusal text. Grammar 58; docs, syntax reference, and CLI reference updated. Tests: 11,038 library, 5,643 CLI, every other binary and the doctests pass; docs-check passes; clippy passes apart from the base failure in the follow-up note. Benchmark: ordinary lanes 0.98 to 1.05 of the base; an answered dry run is 118.5 ms p50 and 170.3 ms p95 on a busy host against the 150 ms preview budget, recorded in docs/develop/capture-performance.md.

## Dependencies

- **Blocks:** [bob-cli-13r.1.12](bob-cli-13r.1.12.md) ◐ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13r.1.13](bob-cli-13r.1.13.md) ◐ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13r.1.6](bob-cli-13r.1.6.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13r.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.7/README.md) | [bob-cli-13r.1.7](bob-cli-13r.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9425a70`](https://github.com/bobs-org/bob-cli/commit/9425a709c97cc981db3f2488b20b6758daafd076) | feat(capture): answer and finish a question in one draft | [bob-cli-13r.1.7](bob-cli-13r.1.7.md) | 2026-12-23 05:21:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13r.1.7][1] | Confirm the phase bead closed | 2 |
| read-by | [agent:bob-cli-13r.1.9][2] | How the earlier Obsidian phase deployed | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.7/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.9/README.md

<!-- sase:referenced-by:end -->
