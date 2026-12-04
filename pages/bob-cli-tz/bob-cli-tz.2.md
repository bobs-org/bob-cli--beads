# Bead: bob-cli-tz.2 — Track model: shared projection, \`tracks:\` key, membership, and path identity

[Bead Pages](../README.md) / [bob-cli-tz](README.md) / bob-cli-tz.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7g.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7g.final.w0.md) · **Assignee:** `bob-cli-tz.2` · **Size:** medium
**Created:** 2026-12-03 16:29:58 EST · **Closed:** 2026-12-03 18:06:37 EST
**Plan:** [202612/album\_tracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_tracks.md)

## Description

track_model: move the engine-neutral record projection out of the note-snapshot album edition into `albums::projection`, parse the album's optional `tracks:` key, validate choice keys as path-safe, reserve the `tracks` stem and `track` noun, and add the pure overlapping-membership projector, walk-order filter, and track path predicate. No file I/O.

## Notes

[2026-12-03T23:06:28Z · bob-cli-tz.2] PROPOSED FOLLOW-UP: full-suite failures (15 meet_route filing/reroot, pandoc/diagram goldens, ref_library attach, recatalog snapshot-reader, catalog/completion/callouts/transclusion/album-subgroup) reproduce identically on the untouched base tree and are unrelated to track_model

[2026-12-03T23:06:37Z · bob-cli-tz.2] track_model done: albums::projection holds the moved engine-neutral record projection (shared fence parser; all edition tests except one pre-existing base failure pass unchanged), AlbumDeclaration gains tracks/tracks_authored with full tracks: parsing + album_tracks_invalid/album_track_key_unsafe findings + fingerprint binding, noun track reserved, stem tracks refused in records new/capture, plus pure membership/walk-order/path-identity model with 15 new tests; fmt clean, just lint 0 errors, lib 8900 ok / cli 4641 ok with only the 30 base-identical pre-existing failures

## Dependencies

- **Blocks:** [bob-cli-tz.4](bob-cli-tz.4.md) ✓ · ⧖ 2026-12-03
- **Blocks:** [bob-cli-tz.5](bob-cli-tz.5.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-tz.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.2/README.md) | [bob-cli-tz.2](bob-cli-tz.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`bdfd856`](https://github.com/bobs-org/bob-cli/commit/bdfd8566fc7b7984c70428870162076d22fe8bf5) | feat(albums): extract engine-neutral projection and add tracks selection model | [bob-cli-tz.2](bob-cli-tz.2.md) | 2026-12-03 18:08:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tz.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-tz.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-tz.land.md

<!-- sase:referenced-by:end -->
