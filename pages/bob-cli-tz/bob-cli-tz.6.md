# Bead: bob-cli-tz.6 — \`bob albums sync\` writes tracks; list and check report them

[Bead Pages](../README.md) / [bob-cli-tz](README.md) / bob-cli-tz.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7g.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7g.final.w0.md) · **Assignee:** `bob-cli-tz.6` · **Size:** medium
**Created:** 2026-12-03 16:29:58 EST · **Closed:** 2026-12-03 20:35:16 EST
**Plan:** [202612/album\_tracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_tracks.md)

## Description

track_sync: plan track creates, updates, and deletes from the sync snapshot with full-byte member guards, verify them after the write, report per-album `tracks` objects, findings, and the `album_tracks_v1` capability in list and check, tag `kind: "track"` changes with actions, and document the behaviour and JSON.

## Notes

[2026-12-04T01:34:02Z · bob-cli-tz.6] PROPOSED FOLLOW-UP: Fix the existing docs privacy lint at docs/develop/plugins/editor-performance.md:231 (the file is unchanged in this phase and the docs-check failure is reproducible from that source line).

[2026-12-04T01:35:16Z · bob-cli-tz.6] Implemented stored track sync, guarded create/update/delete transactions, list/check JSON reporting, docs, and coverage. Verified albums_sync CLI (24 passed), albums list/check CLI (27 passed), and the member-byte race unit test (1 passed); just docs-gen passed. just docs-check remains blocked by the pre-existing privacy lint recorded above.

## Dependencies

- **Depends on:** [bob-cli-tz.1](bob-cli-tz.1.md) ✓ · ⧖ 2026-12-03
- **Depends on:** [bob-cli-tz.3](bob-cli-tz.3.md) ✓ · ⧖ 2026-12-03
- **Depends on:** [bob-cli-tz.4](bob-cli-tz.4.md) ✓ · ⧖ 2026-12-03
- **Depends on:** [bob-cli-tz.5](bob-cli-tz.5.md) ✓ · ⧖ 2026-12-03
- **Blocks:** [bob-cli-tz.7](bob-cli-tz.7.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-tz.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.6/README.md) | [bob-cli-tz.6](bob-cli-tz.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`410ab89`](https://github.com/bobs-org/bob-cli/commit/410ab8984574db5a362215922ac00f3e16bf7efe) | feat(albums): sync stored track projections and reporting | [bob-cli-tz.6](bob-cli-tz.6.md) | 2026-12-03 20:36:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tz.6][1] | Confirm the phase note and status before closing | 3 |
| read-by | [agent:bob-cli-tz.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-tz.land.md

<!-- sase:referenced-by:end -->
