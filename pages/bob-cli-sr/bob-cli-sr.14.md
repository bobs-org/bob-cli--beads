# Bead: bob-cli-sr.14 — Record the line-owned clip rule in memory

[Bead Pages](../README.md) / [bob-cli-sr](README.md) / bob-cli-sr.14

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.72.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.72.linker.w0.md) · **Assignee:** `bob-cli-sr.14` · **Size:** small
**Created:** 2026-12-01 12:12:53 EST · **Closed:** 2026-12-02 10:01:21 EST
**Plan:** [202612/capture\_clip\_line\_owned.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_line_owned.md)

## Description

clip-memory: apply only the accepted memory decisions: add the new decision record with supersession marks, and correct the project-note glossary. File a `PROPOSED FOLLOW-UP:` note for each declined one.

## Notes

[2026-12-02T15:00:46Z · bob-cli-sr.14] PROPOSED FOLLOW-UP: master HEAD c4ae66b4 does not compile — src/native/capture_language/draft.rs:1685/1688 call note_goto_query_token/task_goto_query_token without importing them from capture_language::tokens (E0425), so `cargo build --locked --bin bob` and every `just all`/real-bob docs test fail on a clean tree; introduced by bob-cli-sz.1 (epic bob-cli-sz, still in progress), still unfixed on origin/master 5b575c3d.

[2026-12-02T15:00:53Z · bob-cli-sr.14] PROPOSED FOLLOW-UP: `just docs-check` lint is red on clean HEAD c4ae66b4 — docs/reference/capture-syntax.md is 6056 words, over the 6000-word reference/ budget (last grown by a5d1823b, bob-cli-sz); also fails tools/docs test_lint.py::test_real_site_passes_lint and ::test_contract_grammar_examples_survive. Not covered by bob-cli-s2 (json-outputs.md only).

[2026-12-02T15:01:01Z · bob-cli-sr.14] PROPOSED FOLLOW-UP: tools/docs test_capture_token_coverage.py::test_every_capture_token_has_a_literal_query_at_its_heading fails on clean HEAD c4ae66b4 — the `\<query>` and `\\<query>` token rows lack a literal search query at their #slash-picker / #double-slash-picker headings after the backslash Go To move (bob-cli-sz).

[2026-12-02T15:01:21Z · bob-cli-sr.14] Both accepted memory decisions applied via /sase_memory_write: added decisions/capture-clip-is-line-owned.md (rule, three scopes, slot rule; why line ownership beat an allowlist, the one-bullet interim, and the grammar-40 status quo; cost = grammar-41 ! plus surface agreement; reopens on history indexing, a project parent-line home, or restored item scope; cites research report, plan/epic bob-cli-sr, 52db8a37). Marked capture-bullets-mirror-the-task-block and capture-sigils-say-where-what-how superseded-in-part with superseded_by + one-line back-links; existing-task-links-carry-notes untouched. Rewrote the project-note-capture glossary refusal sentence (parent-line %c and --clip refused; ## Tasks rows, nested lines, bold sections clip beneath their line). Ran sase memory init and bob-docs gen (docs/develop/decisions.md, docs/reference/glossary.md regenerated; gen --check clean). sase memory read renders the strand with all links resolved; the two init link warnings are pre-existing in capture-sigils' immutable body. docs-check and 3 tools/docs tests + 3 errors fail identically on clean HEAD c4ae66b4 (recorded as PROPOSED FOLLOW-UPs, incl. master not compiling). No Rust touched.

## Dependencies

- **Depends on:** [bob-cli-sr.6](bob-cli-sr.6.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-sr.8](bob-cli-sr.8.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sr.14](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.14/README.md) | [bob-cli-sr.14](bob-cli-sr.14.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`7959344`](https://github.com/bobs-org/bob-cli/commit/7959344f09197d549454005f3a304a0337fef2d0) | docs(memory): record the line-owned %c clip decision | [bob-cli-sr.14](bob-cli-sr.14.md) | 2026-12-02 10:02:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sr.14][1] | Need the phase scope and design file | 1 |
| read-by | [agent:h7][2] | Check status of in-progress phases for the %c user guide | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.14/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.h7/README.md

<!-- sase:referenced-by:end -->
