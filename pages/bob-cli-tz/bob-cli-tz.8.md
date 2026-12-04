# Bead: bob-cli-tz.8 — Track UX: open the record, edit guard, stale-on-open refresh, Restore

[Bead Pages](../README.md) / [bob-cli-tz](README.md) / bob-cli-tz.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7g.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7g.final.w0.md) · **Assignee:** `bob-cli-tz.8` · **Size:** medium
**Created:** 2026-12-03 16:29:58 EST · **Closed:** 2026-12-03 21:44:24 EST
**Plan:** [202612/album\_tracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_tracks.md)

## Description

track_card_ux: add the open-record-at-this-section command, the first-edit notice, the single-flight refresh when a stale or missing track is opened, and the confirmed Restore for a track edited by hand.

## Notes

[2026-12-04T02:43:55Z · bob-cli-tz.8] PROPOSED FOLLOW-UP: Remove the clean-base home path from docs/develop/editor-performance.md — docs-check assembles the file as docs/develop/plugins/editor-performance.md and fails privacy lint at line 231; the source hit is already present at linked-repo HEAD 70f4eb10.

[2026-12-04T02:44:24Z · bob-cli-tz.8] Implemented track open-at-section command, first-edit notice, stale/missing refresh dedupe, confirmed Restore, and navigation missing-track sync integration. Verified npm build, build:check, docs:inventory:check, 8 UX tests, 1 performance test, 17 track-card tests, 11 album-record tests, and 59 navigation group-link tests plus parent-record tests. docs:check retains a clean-base privacy lint failure recorded as PROPOSED FOLLOW-UP. bob plugins sync was attempted and refused overwrite while this build remains uncommitted; host finalization will commit the linked repo.

## Dependencies

- **Depends on:** [bob-cli-tz.7](bob-cli-tz.7.md) ✓ · ⧖ 2026-12-03
- **Blocks:** [bob-cli-tz.9](bob-cli-tz.9.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-tz.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.8/README.md) | [bob-cli-tz.8](bob-cli-tz.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@426ff11`](https://github.com/bobs-org/bob-plugins/commit/426ff11b5362c336c55cd300a4715465bca03f71) | feat(track-card): add track record UX and restore | [bob-cli-tz.8](bob-cli-tz.8.md) | 2026-12-03 21:45:50 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tz.8][1] | Confirm the verified completion and recorded clean-base docs follow-up before closing this phase | 3 |
| read-by | [agent:bob-cli-tz.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.8/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-tz.land.md

<!-- sase:referenced-by:end -->
