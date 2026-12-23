# Bead: bob-cli-13r.1.5 — File an answer as a linked record

[Bead Pages](../README.md) / [bob-cli-13r.1](bob-cli-13r.1.md) / bob-cli-13r.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13r.plan.md) · **Assignee:** `bob-cli-13r.1.5` · **Size:** medium
**Created:** 2026-12-22 20:33:25 EST · **Closed:** 2026-12-23 01:29:32 EST
**Plan:** [202612/question\_tasks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_tasks.md)

## Description

file-record: add bob questions file and check, with topic creation, links both ways and one form contract for every client.

## Notes

[2026-12-23T06:29:10Z · bob-cli-13r.1.5] For close-rule, capture-answer and answer-card: src/native/questions/file.rs holds the one planner. plan_filing(vault, lookup, FileInput, now) never writes and returns the Form (the `form` object of `bob questions file -d -f json`, docs/questions.md section The form) plus the staged files; file_answer commits them with write_staged_files_guarded. Both are pub(super) and Filing.staged is private, so widen them where capture needs them. The planner reads the question note from disk: a capture that already staged edits to that note must merge, not stage it twice. "Filed" is still QuestionLookup::state. Clients should send the shown answer digest back with --expect (or `none`).

[2026-12-23T06:29:18Z · bob-cli-13r.1.5] For turn-on: filing needs the album fields topic (choices), area, ask and answer; question.md in the vault has all four today. `bob questions check` exits 1 when it finds problems, so run it once after turning questions on. New refusal codes: agent_refused, form_incomplete, answer_differs, title_taken, title_fixed, invalid_title, invalid_topic, no_new_topic, question_album_invalid, task_in_album.

[2026-12-23T06:29:25Z · bob-cli-13r.1.5] Also fixed while here: the project catalog dropped the words in front of a Markdown link in a ^prj title ("Read [the docs](url)" became "the docs"). Generated project lists may gain those words at the next sync.

[2026-12-23T06:29:32Z · bob-cli-13r.1.5] Added bob questions file and bob questions check with topic creation, two-way links and the shared form contract. Verified: an injected failure at each written file (first record with a new folder, and a new topic with a neighbour walk edit) leaves the vault byte-identical; filing twice, filing concurrently, and filing after a lost link or renamed record all leave one record; every fix command printed by check works; off-state, agent, inbox, album-field and --expect refusals are tested. On top of origin/master 76f2f9194: cargo fmt, just lint, all library, CLI and other test binaries, doctests and just docs-check pass. Tried by hand in a scratch vault, never the live one.

## Dependencies

- **Depends on:** [bob-cli-13r.1.1](bob-cli-13r.1.1.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13r.1.4](bob-cli-13r.1.4.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13r.1.6](bob-cli-13r.1.6.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13r.1.9](bob-cli-13r.1.9.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13r.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.5/README.md) | [bob-cli-13r.1.5](bob-cli-13r.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`37394e1`](https://github.com/bobs-org/bob-cli/commit/37394e1d73415e67ba072218af522c0d7cf42f75) | feat(questions): file an answer as a record linked to its task | [bob-cli-13r.1.5](bob-cli-13r.1.5.md) | 2026-12-23 01:30:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13p.6][1] | Find the plugin twin phase | 1 |
| read-by | [agent:bob-cli-13r.1.5][2] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-13r.1.7][3] | Prior phase notes for capture-answer | 1 |
| read-by | [agent:bob-cli-13r.1.9][4] | See what the record filing phase landed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13p.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.7/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.9/README.md

<!-- sase:referenced-by:end -->
