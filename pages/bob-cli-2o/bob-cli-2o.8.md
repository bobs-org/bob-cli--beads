# Bead: bob-cli-2o.8 — bob-plugins: Ctrl+Shift+P edits the task behind a Task Link

[Bead Pages](../README.md) / [bob-cli-2o](README.md) / bob-cli-2o.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.38` · **Assignee:** `bob-cli-2o.8` · **Size:** medium
**Created:** 2026-09-29 18:09:57 EDT · **Closed:** 2026-09-29 18:29:00 EDT
**Plan:** [202609/pomodoro\_plan\_budget\_now\_tag.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202609/pomodoro_plan_budget_now_tag.md)

## Description

link-picker: on a dedicated Task Link bullet, the bullet-property picker targets the linked task in its own note. Counted `N<Ctrl+Shift+P>` covers the next N sibling links. Future-date picks still prune those links from today's open Pomodoros.

## Notes

[2026-09-29T22:29:00Z · bob-cli-2o.8] link-picker done in bob-plugins bob-navigation-hotkeys 1.38.0: bare/counted Ctrl+Shift+P on dedicated Task Link bullets edits the linked task in its own note (dependsOn hidden, subtitle arrows/links/clamp), cross-note planned writes with preimage refusal, future-date Blocked+prune from today. Verified: npm test 758/758 pass (12 new link-picker tests), npm run validate 6/6, deployed via bob plugins sync (2 copied).

## Dependencies

- **Blocks:** [bob-cli-2o.9](bob-cli-2o.9.md) ✓ · ⧖ 2026-09-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-2o.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-2o.8/README.md) | [bob-cli-2o.8](bob-cli-2o.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@e89f38f`](https://github.com/bobs-org/bob-plugins/commit/e89f38f699df3d31dce035df4c9f1a9926910746) | feat(bob-navigation-hotkeys): task-link property picker with counted batch planning | [bob-cli-2o.8](bob-cli-2o.8.md) | 2026-09-29 18:30:22 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-2o.8][1] | Need the phase scope and design file | 1 |
| read-by | [agent:research.s.cdx][2] | Research bob-cli-2o implementation and closure evidence | 1 |
| read-by | [agent:research.s.cld][3] | Research report on what bob-cli-2o phases implemented and any deviations | 1 |
| read-by | [agent:research.s.grk][4] | Need phase close notes and what shipped for bob-cli-2o research | 1 |
| read-by | [agent:research.s.mus][5] | research bob-cli-2o epic phase scope for report | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-2o.8/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.s.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.s.cld/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.s.grk/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.s.mus/README.md

<!-- sase:referenced-by:end -->
