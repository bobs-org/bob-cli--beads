# Bead: bob-cli-ts.2 — Album edition model: membership, grouping, typed fields, chrome removal

[Bead Pages](../README.md) / [bob-cli-ts](README.md) / bob-cli-ts.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ji](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ji.md) · **Assignee:** `bob-cli-ts.2` · **Size:** medium
**Created:** 2026-12-03 10:56:53 EST · **Closed:** 2026-12-03 11:36:57 EST
**Plan:** [202612/album\_reading\_editions.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_reading_editions.md)

## Description

album_model: an engine-neutral AlbumEdition built from one read of the album and each member. It reuses the albums and records code for registry, folder, grouping and fields. It also covers featured prose, card density, the intro and body extents, and the composite digest, and it fails closed.

## Notes

[2026-12-03T16:36:45Z · bob-cli-ts.2] PROPOSED FOLLOW-UP: Pre-existing clippy collapsible_if failures on clean base (capture/pomodoro_close.rs:368,385 and capture_language/clip_placement.rs:489) block just check; fix those lints separately

[2026-12-03T16:36:57Z · bob-cli-ts.2] album_model landed: new note_snapshot/album.rs with AlbumEdition (single-read membership via shared list_folder_candidates, group_records ordering matching render_callout, typed fields with album-wide featured rule, walk/Source chrome removal, digest, record edition). tally_text exposed, catalog listing factored. Tests: 14 album unit tests pass; records catalog 16, albums 187, note_snapshot 197 pass; fmt clean. Full clippy blocked by 3 pre-existing collapsible_if errors reproduced on clean base (recorded as follow-up). No epic-symbols. Behavior of bob ref create unchanged (not wired).

## Dependencies

- **Blocks:** [bob-cli-ts.4](bob-cli-ts.4.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-ts.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ts.2/README.md) | [bob-cli-ts.2](bob-cli-ts.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d467a4c`](https://github.com/bobs-org/bob-cli/commit/d467a4c4777f86a8e526f8aaa5db96ef40bef305) | feat(albums): add engine-neutral album edition model | [bob-cli-ts.2](bob-cli-ts.2.md) | 2026-12-03 11:37:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ts.2][1] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-ts.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ts.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.land.md

<!-- sase:referenced-by:end -->
