# Bead: bob-cli-12d.1.3 — Add the \]a keys, the lit a selector and the landing toast

[Bead Pages](../README.md) / [bob-cli-12d.1](bob-cli-12d.1.md) / bob-cli-12d.1.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-12d--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-12d.md) · **Assignee:** `bob-cli-12d.1.3` · **Size:** medium
**Created:** 2026-12-22 00:06:36 EST
**Plan:** [202612/agent\_walk.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_walk.md)

## Description

walk: In bob-navigation-hotkeys, add the `a` family to the keys, repeats, selector and walkMode API, show the count beside the letter, land with an informative toast, then build, verify and sync the plugins.

## Notes

[2026-12-22T09:59:20Z · bob-cli-12d.1.3] PROPOSED FOLLOW-UP: Two bob-plugins checks fail the same way on the clean base b8c710d0 — "plugin bundles fit their checked-in ceilings" (bob-sase 92976 > 81958) and "task-structure providers cache forests and update only dirty visible lines" (anatomyRoles.has("link")). Both reproduced in a clean worktree on 2026-12-22 and already proposed on bob-cli-12d.1.2; corroborates those notes. preview-walker-footer still reports only its 12 known n-create checks (bob-cli-sh).

[2026-12-22T09:59:30Z · bob-cli-12d.1.3] STATUS: the code, tests, previews and docs of this phase are done in bob-plugins (nav 2.121.0). Only the vault sync is left. `bob plugins sync` refuses bob-navigation-hotkeys because the vault holds an uncommitted build from bob-cli-11y.land (workspace 12, Linked-from Closed miss copy), and that agent is still waiting on macOS CI. Per bob-plugins docs/develop/deployment.md this phase waits for that build to land and does not force.

## Dependencies

- **Depends on:** [bob-cli-12d.1.2](bob-cli-12d.1.2.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-12d.1.5](bob-cli-12d.1.5.md) ◐ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-12d.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-12d.1.3.md) | [bob-cli-12d.1.3](bob-cli-12d.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@589d091`](https://github.com/bobs-org/bob-plugins/commit/589d09128455ff8893b739670f8409f76dac4b06) | feat(walks): step through the tasks whose agents need Bryan with \]a | [bob-cli-12d.1.3](bob-cli-12d.1.3.md) | 2026-12-22 05:01:37 EST |
