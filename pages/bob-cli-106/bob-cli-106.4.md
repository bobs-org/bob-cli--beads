# Bead: bob-cli-106.4 — JS twin of the line contract in navigation hotkeys

[Bead Pages](../README.md) / [bob-cli-106](README.md) / bob-cli-106.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6z.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6z.plan.md) · **Assignee:** `bob-cli-106.4` · **Size:** medium
**Created:** 2026-12-16 12:30:31 EST · **Closed:** 2026-12-16 13:40:48 EST
**Plan:** [202612/task\_card\_tags.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_card_tags.md)

## Description

nav-twin: Port task_line_tags into a pure JS twin fragment in bob-navigation-hotkeys. Copy the vectors byte-for-byte, and add a parity test that checks them against the bob-cli canonical file and runs every vector group in JS.

## Notes

[2026-12-16T18:40:48Z · bob-cli-106.4] nav-twin landed: 018-task-line-tags-twin.js (read/apply/refusals, 728 lines) + 019-task-line-tags-hide-owner-twin.js (hide_owner + project-scan port, 441 lines) — split in two to respect the 1000-line fragment cap; vectors.json copied byte-for-byte (cmp clean, canonical check ran, not skipped); scripts/test-task-line-tags-twin-copies.cjs runs all 5 groups in JS (8/8 pass) and asserts manifest order + verbatim bundle; test wired into package.json test:unit; cargo test task_line_tags 7/7; build --check, validate-manifests 12/12, test-plugin-build 21/21, neighboring twin-copies 14/14 all green; bob plugins sync deployed nav-hotkeys; epic-symbols clean

## Dependencies

- **Depends on:** [bob-cli-106.2](bob-cli-106.2.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-106.5](bob-cli-106.5.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-106.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-106.4/README.md) | [bob-cli-106.4](bob-cli-106.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@e0a4ba5`](https://github.com/bobs-org/bob-plugins/commit/e0a4ba5ed47cda7c8387090a75c1097d2e794915) | feat(bob-navigation-hotkeys): add JS twin of task\_line\_tags with copy-parity tests | [bob-cli-106.4](bob-cli-106.4.md) | 2026-12-16 13:42:11 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-106.4][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-106.5][2] | Check whether the earlier JavaScript twin phase explicitly covers Next and Blocked checkbox markers needed by this stage | 1 |
| read-by | [agent:bob-cli-106.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-106.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-106.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-106.land.md

<!-- sase:referenced-by:end -->
