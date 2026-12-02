# Bead: bob-cli-sd.8 — MOVED line across Obsidian recognisers and chips

[Bead Pages](../README.md) / [bob-cli-sd](README.md) / bob-cli-sd.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ic](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ic.md) · **Assignee:** `bob-cli-sd.8` · **Size:** medium
**Created:** 2026-11-30 13:04:36 EST · **Closed:** 2026-11-30 14:31:51 EST
**Plan:** [202611/closing\_labels\_move\_dependents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/closing_labels_move_dependents.md)

## Description

plugins-lines: teach every JS managed-line recogniser and twin about MOVED, exempt it from mentions and Task Link scans, render the frozen moved chip in Live Preview and Reading view, add the reopen-notice clause, and copy moved_line vectors.

## Notes

[2026-11-30T19:31:51Z · bob-cli-sd.8] Implemented MOVED handling across all four plugins, synced the rebuilt bundles to the vault, and verified the focused and full npm test suites, build, and diff check.

## Dependencies

- **Depends on:** [bob-cli-sd.1](bob-cli-sd.1.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-sd.10](bob-cli-sd.10.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-sd.9](bob-cli-sd.9.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.8/README.md) | [bob-cli-sd.8](bob-cli-sd.8.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`26388ab`](https://github.com/bobs-org/bob-cli/commit/26388abdd27eef999f5bba8652756a023820634b) | docs(task-relations): document MOVED relation records | [bob-cli-sd.8](bob-cli-sd.8.md) | 2026-11-30 14:33:13 EST |
| bob-plugins | [`bob-plugins@9569c9e`](https://github.com/bobs-org/bob-plugins/commit/9569c9e0ad97d478e6eeb866dbfb311fe0141fe9) | feat(plugins): support frozen MOVED lines | [bob-cli-sd.8](bob-cli-sd.8.md) | 2026-11-30 14:33:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sd.8][1] | Need the phase scope, design file, decisions, and prior notes before implementation | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.8/README.md

<!-- sase:referenced-by:end -->
