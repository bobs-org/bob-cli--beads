# Bead: bob-cli-dm.7.1.1 — Model and display Task Card themes

[Bead Pages](../README.md) / [bob-cli-dm.7.1](bob-cli-dm.7.1.md) / bob-cli-dm.7.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-dm.7` · **Assignee:** `bob-cli-dm.7.1.1` · **Size:** medium
**Created:** 2026-10-28 22:50:54 EDT · **Closed:** 2026-10-28 23:05:08 EDT
**Plan:** [202610/task\_card\_successor\_themes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/task_card_successor_themes.md)

## Description

card-theme-model: extract crowded Task Card helpers, add the theme projection and header/property row, and test suggestion, inheritance, repair, and task scope handling.

## Notes

[2026-10-29T03:05:08Z · bob-cli-dm.7.1.1] Added the immutable theme projection, Task Card header and selectable read-only Theme row, including inherited/explicit, note/reading/review, repair, unknown, unavailable API, Task Link identity, and mixed batch states. Focused Task Card suites and full npm test passed (4,147 tests); npm run validate passed (8/8 plugins); bob-navigation-hotkeys synced successfully. epic-symbols reported no leftovers.

## Dependencies

- **Blocks:** [bob-cli-dm.7.1.2](bob-cli-dm.7.1.2.md) ✓ · ⧖ 2026-10-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-dm.7.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-dm.7.1.1/README.md) | [bob-cli-dm.7.1.1](bob-cli-dm.7.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@14b4fda`](https://github.com/bobs-org/bob-plugins/commit/14b4fdad264afe66a29b3eeddc9b28a1a426fa91) | feat(navigation): project and display Task Card themes | [bob-cli-dm.7.1.1](bob-cli-dm.7.1.1.md) | 2026-10-28 23:06:13 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-dm.7.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-dm.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-e8.7][3] | Check whether existing Task Card theme work already tracks these clean-base test failures | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dm.7.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dm.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-e8.7/README.md

<!-- sase:referenced-by:end -->
