# Bead: bob-cli-vt.1 — The B Bullet link row (read-only)

[Bead Pages](../README.md) / [bob-cli-vt](README.md) / bob-cli-vt.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1l6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1l6.md) · **Assignee:** `bob-cli-vt.1` · **Size:** medium
**Created:** 2026-12-08 06:53:33 EST · **Closed:** 2026-12-08 08:06:22 EST
**Plan:** [202612/copy\_card\_bullet\_link.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/copy_card_bullet_link.md)

## Description

bullet-link-row: add the BULLET group and reserved B row to the nav Copy card with ready, duplicate, and no-id states, a conservative note-bullet predicate, tests, real-Obsidian e2e, docs, and deploy.

## Notes

[2026-12-08T13:06:22Z · bob-cli-vt.1--2] Verified after the empty-bullet display fix and upstream fast-forward: npm run build; npm test (unit and performance suites pass); npm run docs:check (all implemented gates pass); and the Obsidian Copy card e2e (all scenarios and light/dark screenshot coverage pass). Inspected the BULLET and no-ID screenshots. bob plugins sync deployed bob-navigation-hotkeys from this checkout after syncing the landed upstream build; no force was used. sase bead epic-symbols reported no entries.

## Dependencies

- **Blocks:** [bob-cli-vt.3](bob-cli-vt.3.md) ✓ · ⧖ 2026-12-08

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-vt.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vt.1.md) | [bob-cli-vt.1](bob-cli-vt.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@45e1ac8`](https://github.com/bobs-org/bob-plugins/commit/45e1ac8c55017a181043c53f8ac0637bdfd8ce41) | feat(copy-card): add read-only bullet link row | [bob-cli-vt.1](bob-cli-vt.1.md) | 2026-12-08 07:27:32 EST |
| bob-plugins | [`bob-plugins@7cb8d5b`](https://github.com/bobs-org/bob-plugins/commit/7cb8d5b38f8a70941c54c63c58d035acc58b6333) | fix(navigation-hotkeys): clean empty copied bullet titles | [bob-cli-vt.1](bob-cli-vt.1.md) | 2026-12-08 08:08:22 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vt.1--2][1] | Need the assigned task scope before recording verification and closure | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vt.1.md

<!-- sase:referenced-by:end -->
