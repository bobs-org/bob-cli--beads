# Bead: bob-cli-xs.8 — Carries, host chips and the anchor picker on the Record Card

[Bead Pages](../README.md) / [bob-cli-xs](README.md) / bob-cli-xs.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6k.plan.md) · **Assignee:** `bob-cli-xs.8` · **Size:** medium
**Created:** 2026-12-13 18:15:11 EST · **Closed:** 2026-12-14 00:19:33 EST
**Plan:** [202612/prose\_albums.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_albums.md)

## Description

record_beats: show derived Carries and host chips on the Record Card, pick hosts from same-album anchors, and build the shared sheet that resolves a move that would strand folds.

## Notes

[2026-12-14T05:19:33Z · bob-cli-xs.8] Implemented Record Card Carries/Host context, filtered host picker, Managed order, and shared atomic stranded-fold resolution with batch Undo. Verified 121 focused tests, build check, docs check (449 passed, 1 skipped), docs inventory, and synced bundle/styles matching source; no epic symbols remained.

## Dependencies

- **Blocks:** [bob-cli-xs.10](bob-cli-xs.10.md) ✓ · ⧖ 2026-12-13
- **Depends on:** [bob-cli-xs.3](bob-cli-xs.3.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xs.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.8/README.md) | [bob-cli-xs.8](bob-cli-xs.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@55bb30e`](https://github.com/bobs-org/bob-plugins/commit/55bb30e16647465e6ec22a21e3d4c865d2a2d9d5) | feat(record-card): add prose beat hosts and stranded-fold resolution | [bob-cli-xs.8](bob-cli-xs.8.md) | 2026-12-14 00:21:07 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xs.13][1] | Collect measured budgets and follow-ups for the hand-off | 1 |
| read-by | [agent:bob-cli-xs.8][2] | Confirm the phase scope, previous work notes, and design before final verification and close | 3 |
| read-by | [agent:bob-cli-xs.9][3] | Prerequisite/sibling phase progress for schema_prose_row | 1 |
| read-by | [agent:bob-cli-xs.land][4] | Need the child scope and notes | 1 |
| read-by | [agent:ir--code][5] | Check child notes for the same bob-plugins test failures | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.13/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.8/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.9/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ir.md

<!-- sase:referenced-by:end -->
