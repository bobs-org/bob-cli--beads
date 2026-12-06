# Bead: bob-cli-v5.3 — Sibling-scoped arrangement and declared-order writes in the Schema Card

[Bead Pages](../README.md) / [bob-cli-v5](README.md) / bob-cli-v5.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kn](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kn.md) · **Assignee:** `bob-cli-v5.3` · **Size:** medium
**Created:** 2026-12-06 14:46:14 EST · **Closed:** 2026-12-06 16:35:07 EST
**Plan:** [202612/subtrack\_schema\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/subtrack_schema_card.md)

## Description

sibling_arrange: route the Schema Card's reorders, drag, `c` adds, and `p` reparents through the tree core so nested fields move among siblings only, save in declared order with tidy-on-write, land reparents last, and gate parent gestures on album_subtracks_v1.

## Notes

[2026-12-06T21:35:07Z · bob-cli-v5.3--4] Verified the album schema writer self-test with the workspace-built bob binary; bob plugins sync completed successfully; npm run build:check confirmed generated plugin entrypoints are current; epic-symbol scan found no leftovers.

## Dependencies

- **Depends on:** [bob-cli-v5.2](bob-cli-v5.2.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-v5.4](bob-cli-v5.4.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-v5.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-v5.3.md) | [bob-cli-v5.3](bob-cli-v5.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@55df8bf`](https://github.com/bobs-org/bob-plugins/commit/55df8bf8cf272476d86984aeb30229eb16da2cc0) | feat(albums): add sibling-aware schema arrangement | [bob-cli-v5.3](bob-cli-v5.3.md) | 2026-12-06 15:50:09 EST |
| bob-plugins | [`bob-plugins@7416cbf`](https://github.com/bobs-org/bob-plugins/commit/7416cbfd5d0e99103fd268d84341a2add144ebc4) | fix(bob-ledger-tools): verify album track moves before undo | [bob-cli-v5.3](bob-cli-v5.3.md) | 2026-12-06 16:22:08 EST |
