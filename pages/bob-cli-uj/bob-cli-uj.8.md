# Bead: bob-cli-uj.8 — Plugin paths: every track parser, ring, and heading reader learns nesting

[Bead Pages](../README.md) / [bob-cli-uj](README.md) / bob-cli-uj.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7r.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7r.final.w0.md) · **Assignee:** `bob-cli-uj.8` · **Size:** medium
**Created:** 2026-12-05 07:53:58 EST · **Closed:** 2026-12-05 11:18:19 EST
**Plan:** [202612/album\_subtracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_subtracks.md)

## Description

card_paths: in bob-plugins, generalize the 4-segment track path parsers to any depth (card model, header region, album data, nav groups, link guard, schema fallback). Make `track_parent` a managed key and accept a parent-track `↑` hub. Build rings from siblings, normalize mapping-form choices wherever plugins read album YAML, and classify track-page headings by meta-link target (record vs section) in the Records cabinet, open-track-record, body styling, and Record Card anchors.

## Notes

[2026-12-05T16:18:19Z · bob-cli-uj.8] card_paths lands in bob-plugins: every track parser accepts any depth (trackCardParsePath/navGroupsTrackParsePath/albumIsTrackPath/link guard/schema fallback with ancestors), track_parent is managed, rings filter by (field,parent), mapping-form choices normalize via albumChoiceEntry (no [object Object]), headings classify by meta-link target at any level (record vs section with depth) in member rows, open-record, body styling, and Record Card anchors. 190 focused + 288 related unit tests pass; build check and docs inventory clean.

## Dependencies

- **Depends on:** [bob-cli-uj.3](bob-cli-uj.3.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uj.9](bob-cli-uj.9.md) ✓ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-uj.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.8/README.md) | [bob-cli-uj.8](bob-cli-uj.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@13b93e7`](https://github.com/bobs-org/bob-plugins/commit/13b93e73975852be1b9bc1bcd2f20e068db4f3ef) | feat(track-cards): support nested card\_paths with ancestors | [bob-cli-uj.8](bob-cli-uj.8.md) | 2026-12-05 11:19:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uj.8][1] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-uj.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.8/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-uj.land.md

<!-- sase:referenced-by:end -->
