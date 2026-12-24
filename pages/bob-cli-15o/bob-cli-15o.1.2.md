# Bead: bob-cli-15o.1.2 — Walk, index, and Area Card counts by root

[Bead Pages](../README.md) / [bob-cli-15o.1](bob-cli-15o.1.md) / bob-cli-15o.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15o.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15o.plan.md) · **Assignee:** `bob-cli-15o.1.2` · **Size:** medium
**Created:** 2026-12-24 08:42:52 EST · **Closed:** 2026-12-24 11:39:16 EST
**Plan:** [202612/question\_root\_field.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_root_field.md)

## Description

root-views: bob-cli. Group the album walk and index by root, count records under the nearest area, report the choosable roots, and add the capability and host probe.

## Notes

[2026-12-24T16:38:53Z · bob-cli-15o.1.2] PROPOSED FOLLOW-UP: printed track pages may order an area-walk album differently from its stored tracks — printed_walk_order (src/native/albums/walk.rs) passes no areas, so a prose-free album that walks by `area` and declares `tracks:` would print its track members in title order while `bob albums sync` writes them in area order. Seen by reading the code only, not reproduced; it predates this phase, and root-field albums are not affected because the printed bundle now carries the vault roots.

[2026-12-24T16:39:02Z · bob-cli-15o.1.2] HAND-OFF for root-cards: `bob albums list -f json` now has capability `album_root_field_v1` and, only when a listed album has a `values: root` field, top-level `roots[]` rows {link, note, title, kind: area|project, area: nearest area title or null}, open roots only, in root order. A root group in `groups[]`, `walk.groups[]`, and `slices[].lead` has value `"[[link]]"` and label = the note title; the trailing needs group has value null and label `⚠️ Needs root`. `group_field` is `root` when no choices field heads the index; `index_group_by` stays null. A stored link to a project that later moved under another one counts for the root above it. bob-plugins docs/record-card.md still says root albums walk by `area` when `walk_by` is unset; it now also covers `root`. That page is git-ignored in bob-cli, so change it in bob-plugins.

[2026-12-24T16:39:16Z · bob-cli-15o.1.2] Root-field albums walk, index, print, and count by root. Verified: new tests/cli/albums_root_field.rs builds a scratch album with records under dev, bob, a closed project, a moved sub-project, a project with no area, and two deleted notes; it gives the expected walk, index, tally, slices, and roots[], slice counts plus needs_area equal the record count, and a second bob albums sync changes and commits nothing. The same test shows records new, records update, capture, albums update, task merge, and a capture move each leave nothing for a sync to change. A printed-edition test covers live and kept prints and keeps the version digest. On a private copy of the vault, old and new bob gave the same album list except for the new capability, and both found nothing to sync, so podcasts and quotes are unchanged. sase tool run check passed (run 3a088c3002ad9939f9e3f16c3c4cb283); just docs-check and just check-scripts passed. After that run only one docs table row changed. The change also applies cleanly to origin/master 8ff120c22, where the affected unit (1921) and CLI (3301) tests pass. The live vault was only read.

## Dependencies

- **Depends on:** [bob-cli-15o.1.1](bob-cli-15o.1.1.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [bob-cli-15o.1.3](bob-cli-15o.1.3.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15o.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.2/README.md) | [bob-cli-15o.1.2](bob-cli-15o.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`29cfb2e`](https://github.com/bobs-org/bob-cli/commit/29cfb2e66cc4be3916c8efc90299c0c25cee7bc8) | feat(albums): walk, index, and count root-field albums by root | [bob-cli-15o.1.2](bob-cli-15o.1.2.md) | 2026-12-24 11:40:36 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15o.1.2][1] | Confirm the close landed | 3 |
| read-by | [agent:bob-cli-15o.1.5][2] | Need what earlier phases landed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.5/README.md

<!-- sase:referenced-by:end -->
