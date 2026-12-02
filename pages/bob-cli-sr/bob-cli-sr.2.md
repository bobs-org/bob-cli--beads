# Bead: bob-cli-sr.2 — Fix the live %c data-loss and notebook defects

[Bead Pages](../README.md) / [bob-cli-sr](README.md) / bob-cli-sr.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.72.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.72.linker.w0.md) · **Assignee:** `bob-cli-sr.2` · **Size:** small
**Created:** 2026-12-01 12:12:52 EST · **Closed:** 2026-12-01 12:46:36 EST
**Plan:** [202612/capture\_clip\_line\_owned.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_line_owned.md)

## Description

clip-bug-fixes: make `@route+id [ ] text %c` write its clip nested under the new requirement (bob-cli-so), stop notebook child bullets leaking a literal `%c`, and stop bodyless notebook clips writing an empty wrapper bullet (bob-cli-sp). Regression tests for all three.

## Notes

[2026-12-01T17:46:36Z · bob-cli-sr.2] clip-bug-fixes done: SameLineReq nests clip under new requirement (vault + preview agree, attachments linked); notebook child %c stripped; bodyless @nb/@nb#Section/@nb+id file clip directly with no wrapper (stamped top-level, unstamped sub-note, task_line empty, human prints once). Tests: same_line_requirement_nests_clip_under_new_requirement, notebook_child_bullet_strips_consumed_clip_marker, bodyless_notebook_clips_file_directly_without_wrapper; capture::clip_notes (8), capture::notebook_notes (25), capture::clip (22), all capture:: (2258) green; fmt clean; clippy gate exit 0. Closed bob-cli-so and bob-cli-sp with verification notes.

## Dependencies

- **Blocks:** [bob-cli-sr.5](bob-cli-sr.5.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sr.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.2/README.md) | [bob-cli-sr.2](bob-cli-sr.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c72086c`](https://github.com/bobs-org/bob-cli/commit/c72086cbce061abf2a9089a5e2a685f473be38df) | fix(capture): nest same-line req clips and repair notebook clip wrappers | [bob-cli-sr.2](bob-cli-sr.2.md) | 2026-12-01 12:47:57 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sr.2][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.2/README.md

<!-- sase:referenced-by:end -->
