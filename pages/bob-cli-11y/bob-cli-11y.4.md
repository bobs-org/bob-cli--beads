# Bead: bob-cli-11y.4 — (( LINK band scope for every proseField host

[Bead Pages](../README.md) / [bob-cli-11y](README.md) / bob-cli-11y.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9y.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9y.plan.md) · **Assignee:** `bob-cli-11y.4` · **Size:** small
**Created:** 2026-12-21 10:35:45 EST · **Closed:** 2026-12-21 13:27:58 EST
**Plan:** [202612/task\_picker\_closed\_scope.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_picker_closed_scope.md)

## Description

obsidian-prose-band: give each prose `((` token its own Open ⇄ Closed scope through `api.taskLinks` v2, with the band header, pill, keycap, and empty copy, falling back cleanly on v1.

## Notes

[2026-12-21T18:27:39Z · bob-cli-11y.4] PROPOSED FOLLOW-UP: docs-check lint word budgets already over cap on files this phase did not touch (docs/develop/plugins/plugin-apis.md 10737/8000, docs/reference/plugins/bob-navigation-hotkeys.md 6026/6000); needs a task bead for budget relief, not a phase fix

[2026-12-21T18:27:58Z · bob-cli-11y.4] obsidian-prose-band done: per-token Open/Closed scope in 189e via api.taskLinks v2 explicit scope (v1 keeps mixed ranking, no toggle); Mod+X before Meta early-return with cut-on-selection; header pill+keycap, counted empty copy, close/Archived badges, no-dim closed rows, live-region announcement. 8 new band tests pass (27/27 file, 94/94 prose suite, 56/56 scope/relation suites); build:check, manifests, docs-inventory pass; plugins synced. Pre-existing docs-check word-budget lint on untouched files filed as follow-up.

## Dependencies

- **Depends on:** [bob-cli-11y.3](bob-cli-11y.3.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-11y.8](bob-cli-11y.8.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-11y.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.4/README.md) | [bob-cli-11y.4](bob-cli-11y.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@f146a96`](https://github.com/bobs-org/bob-plugins/commit/f146a96bcc95d00dcc3736610d1fd66dcd1b9ff1) | feat(prose-tasks): add per-token Open/Closed scope to (( LINK band | [bob-cli-11y.4](bob-cli-11y.4.md) | 2026-12-21 13:29:17 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11y.4][1] | check phase notes for prior work | 3 |
| read-by | [agent:bob-cli-11y.8][2] | Sibling phase outcomes for the docs sweep | 1 |
| read-by | [agent:bob-cli-11y.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.8/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11y.land.md

<!-- sase:referenced-by:end -->
