# Bead: bob-cli-w1.4 — Hide notes in bob ref create editions and add --show-hidden

[Bead Pages](../README.md) / [bob-cli-w1](README.md) / bob-cli-w1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8n.plan` · **Assignee:** `bob-cli-w1.4` · **Size:** medium
**Created:** 2026-12-08 14:29:06 EST · **Closed:** 2026-12-08 17:59:54 EST
**Plan:** [202612/hide\_tag\_note\_bullets.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/hide_tag_note_bullets.md)

## Description

edition-hiding: run the shared pass on every edition record body before density, print per-card and masthead counts plus dry-run lines, add the --show-hidden flag with its refusals, and write the canonical Hidden notes docs section.

## Notes

[2026-12-08T22:59:08Z · bob-cli-w1.4] PROPOSED FOLLOW-UP: capture_language hide tests fail on clean master (10005b1f) — hide_is_accepted_only_as_a_whole_tag_on_record_note_lines asserts #hide on notes[0].lines[0] even when the tag is a nested child; record_hide_note_tags_are_not_task_type_spans_or_completions matches CaptureKind::RecordNote but @eat/ramen_nagi parses as RecordUpdate. Identical failure with and without this phase; do not keep w1.4 open.

[2026-12-08T22:59:29Z · bob-cli-w1.4] PROPOSED FOLLOW-UP: Phase 2 ordinary-note hiding — an AST pass in note_snapshot/visibility.rs so -U applies to ordinary, notebook, area, and project snapshots; v1 editions accept -U on those kinds and change nothing.

[2026-12-08T22:59:54Z · bob-cli-w1.4] Edition-hiding: -U/--show-hidden on bob ref create album/track/record editions; hide_record_notes before density; card meta, masthead, dry-run omitted, and hidden: N notes shown. Verified unit goldens (album/record/track hidden and shown), CLI dry-run and refusals, create help -U, just docs-gen/docs-check, fmt, clippy. Two capture_language hide tests fail identically on clean master 10005b1f (PROPOSED FOLLOW-UP). No epic-symbol leftovers. Glossary memory left for track-hiding.

## Dependencies

- **Depends on:** [bob-cli-w1.1](bob-cli-w1.1.md) ✓ · ⧖ 2026-12-08
- **Depends on:** [bob-cli-w1.2](bob-cli-w1.2.md) ✓ · ⧖ 2026-12-08
- **Blocks:** [bob-cli-w1.5](bob-cli-w1.5.md) ✓ · ⧖ 2026-12-08
- **Blocks:** [bob-cli-w1.6](bob-cli-w1.6.md) ✓ · ⧖ 2026-12-08

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w1.4/README.md) | [bob-cli-w1.4](bob-cli-w1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`36ef626`](https://github.com/bobs-org/bob-cli/commit/36ef6260eb04a8129142e820fd826a0c4f4ad296) | feat(hide): hide tagged notes in bob ref create editions | [bob-cli-w1.4](bob-cli-w1.4.md) | 2026-12-08 18:01:29 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w1.4][1] | Need the phase scope and design file | 4 |
| read-by | [agent:bob-cli-w1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-w1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-w1.land/README.md

<!-- sase:referenced-by:end -->
