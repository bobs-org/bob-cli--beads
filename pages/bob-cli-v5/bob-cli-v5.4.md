# Bead: bob-cli-v5.4 — Quiet outline painting for nested Choices fields

[Bead Pages](../README.md) / [bob-cli-v5](README.md) / bob-cli-v5.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kn](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kn.md) · **Assignee:** `bob-cli-v5.4` · **Size:** medium
**Created:** 2026-12-06 14:46:14 EST · **Closed:** 2026-12-06 17:05:32 EST
**Plan:** [202612/subtrack\_schema\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/subtrack_schema_card.md)

## Description

outline_visuals: paint nested fields as a hairline-rail outline with child tallies, a tinted selected subtree, capped indentation, no overflow, a full accessible tree, forced-colors support, and a reduced-motion-aware first-nest animation, while flat fields keep the chip cloud.

## Notes

[2026-12-06T22:05:12Z · bob-cli-v5.4] PROPOSED FOLLOW-UP: choice-pickers Parent hint test omits album_subtracks_v1 so the parent row is gated off — reproduces on clean HEAD (v5.5 parent_picker owns the fixture).

[2026-12-06T22:05:13Z · bob-cli-v5.4] PROPOSED FOLLOW-UP: plugin gap-notes vectors.json drifted from bob-cli canonical fixture (test-gap-notes-model-twin-copies) — unrelated to outline_visuals; reproduces without these files.

[2026-12-06T22:05:32Z · bob-cli-v5.4] Nested Schema Card Choices paint as a hairline-rail WAI-ARIA tree (tallies, selected-subtree tint, cap 5/3 with ancestor pills, 140ms first-nest FLIP, forced-colors). Flat fields keep the chip cloud. DOM tests cover ARIA, cap, ghosts, projected sibling order, and byte-identical flat markup; UI e2e source asserts the 375 overflow probe. npm run build, docs:check, outline/arrange/place-drag tests, and UI self-test with BOB_BIN passed. Two npm test failures reproduce on clean HEAD (choice-pickers parent hint missing album_subtracks_v1; gap-notes fixture drift) and are noted as follow-ups. Memory notes not edited. Plugin 1.187.13 synced.

## Dependencies

- **Depends on:** [bob-cli-v5.3](bob-cli-v5.3.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-v5.5](bob-cli-v5.5.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-v5.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.4/README.md) | [bob-cli-v5.4](bob-cli-v5.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@792706e`](https://github.com/bobs-org/bob-plugins/commit/792706e2ec38b505bdcbd9e9532a0f79d8741565) | feat(albums): paint nested Schema Card choices as a quiet outline | [bob-cli-v5.4](bob-cli-v5.4.md) | 2026-12-06 17:06:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-v5.4][1] | Need the phase scope, design file, notes, and DECISIONS | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.4/README.md

<!-- sase:referenced-by:end -->
