# Bead: bob-cli-va.2 — Render page-local prose-grammar numbers on numbered-field track pages

[Bead Pages](../README.md) / [bob-cli-va](README.md) / bob-cli-va.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.86.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.86.plan.md) · **Assignee:** `bob-cli-va.2` · **Size:** medium
**Created:** 2026-12-06 16:18:37 EST · **Closed:** 2026-12-06 18:26:35 EST
**Plan:** [202612/track\_section\_numbering.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_section_numbering.md)

## Description

numbered-track-render: move the prose token grammar into a shared markdown module, thread a page-local counter through the track renderer, emit the section_numbers page gate and token escape, add the capability and numbered goldens, and document the rules.

## Notes

[2026-12-06T23:26:20Z · bob-cli-va.2] PROPOSED FOLLOW-UP: cargo test --lib shows 25 pre-existing pandoc/highlights failures (extension alerts not supported for commonmark_x); verify on clean base and track if needed

[2026-12-06T23:26:35Z · bob-cli-va.2] numbered-track-render done: shared section_number grammar, page-local counter with section_numbers gate and token escape, album_track_numbers_v1 + tracks.fields.numbered, chapter-what/macros-numbered goldens, 33 track + 9 markdown + prose + 2 numbered sync CLI tests pass, docs-check pass; 25 pandoc lib failures pre-existing (noted as follow-up)

## Dependencies

- **Depends on:** [bob-cli-va.1](bob-cli-va.1.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-va.5](bob-cli-va.5.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-va.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-va.2/README.md) | [bob-cli-va.2](bob-cli-va.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`230c837`](https://github.com/bobs-org/bob-cli/commit/230c837f1ae65fcd0ff661672ed9117f144e227c) | feat(albums): number sections on opted-in track pages | [bob-cli-va.2](bob-cli-va.2.md) | 2026-12-06 18:27:45 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-va.2][1] | Need full bead with notes | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-va.2/README.md

<!-- sase:referenced-by:end -->
