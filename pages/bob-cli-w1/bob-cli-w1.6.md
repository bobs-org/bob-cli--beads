# Bead: bob-cli-w1.6 — Hide notes in stored album tracks

[Bead Pages](../README.md) / [bob-cli-w1](README.md) / bob-cli-w1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8n.plan` · **Assignee:** `bob-cli-w1.6` · **Size:** medium
**Created:** 2026-12-08 14:29:06 EST · **Closed:** 2026-12-08 19:06:31 EST
**Plan:** [202612/hide\_tag\_note\_bullets.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/hide_tag_note_bullets.md)

## Description

track-hiding: run the shared pass before empty-Notes stripping in the track body cache, add the per-record meta segment and the track-header tally segment, keep TRACK_VERSION 1, and document the track surfaces.

## Notes

[2026-12-09T00:06:31Z · bob-cli-w1.6] Track hiding landed: body cache runs hide_record_notes first (TRACK_VERSION stays 1), per-record meta appends 'N hidden notes' as plain text, [!track] title appends the inclusive page total before any lede, section captions untouched. Verified: 4 new unit tests (mixed/all-hidden incl. counted-once, parent total over subtracks, footnote-orphan accepted in v1, no-hide byte-identity + rerender Current); existing track goldens unchanged; lib albums 295, tracks::render 38, hidden_notes 9, cli albums_sync 30, cli albums 111, capture::record 62, album_create 13, highlights 719 all pass; cargo fmt clean; just lint gate clean; just docs-check passed. No epic symbols remain. Glossary memory paragraph already landed in w1.1 so no new memory edit.

## Dependencies

- **Depends on:** [bob-cli-w1.1](bob-cli-w1.1.md) ✓ · ⧖ 2026-12-08
- **Depends on:** [bob-cli-w1.4](bob-cli-w1.4.md) ✓ · ⧖ 2026-12-08

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w1.6/README.md) | [bob-cli-w1.6](bob-cli-w1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9c46f81`](https://github.com/bobs-org/bob-cli/commit/9c46f8192d878c989c489496690b78e41ce9cc92) | feat(albums): hide #hide note subtrees on album track sync | [bob-cli-w1.6](bob-cli-w1.6.md) | 2026-12-08 19:08:04 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w1.6][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-w1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-w1.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-w1.land/README.md

<!-- sase:referenced-by:end -->
