# Bead: bob-cli-12d.1.2 — Build the live agent queue and its footer panel

[Bead Pages](../README.md) / [bob-cli-12d.1](bob-cli-12d.1.md) / bob-cli-12d.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-12d--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-12d.md) · **Assignee:** `bob-cli-12d.1.2` · **Size:** medium
**Created:** 2026-12-22 00:06:36 EST · **Closed:** 2026-12-22 04:04:00 EST
**Plan:** [202612/agent\_walk.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_walk.md)

## Description

engine: In bob-ledger-tools, build the memoized agent-walk queue API from live Tasks and agent-note facts, prove it against Bob's vectors, push attention with a count, and paint the `a` walker-footer panel.

## Notes

[2026-12-22T09:02:50Z · bob-cli-12d.1.2] HANDOFF for the walk phase (bob-cli-12d.1.3): api.agentWalk v1 has queue(), which returns a frozen { available: true, entries, counts: { tasks, needs_you, failed, review }, tier, label, indexing } or { available: false, reason } with reason "tasks" (Tasks still loading), "config" (plus message, the wording bob uses) or "error". indexing counts linked notes that have no metadata yet, so an empty queue with indexing > 0 is not "Agents clear". Entries carry key, path, line, lineNumber, originalMarkdown, text, blockId, created, group, groupLabel, linkPath, linkCh, stem, agent, machine, state, reason, stateSince, summary, origin, rank, total, groupRank, groupTotal. linkCh is 0 when the winner is the first agent link on the line, else a UTF-16 column just inside its [[. Ledger pushes setAttention("a", { tier, label, count }) only to walkMode version 10 or later (AGENT_WALKER_FOOTER_NAV_VERSION) and shows the a panel only there, so both stay dark until navigation ships v10. preview-walker-footer has a- fixtures, but its integrated selector loop and docs/develop/plugin-apis.md still need a.

[2026-12-22T09:02:59Z · bob-cli-12d.1.2] PROPOSED FOLLOW-UP: Bring the bob-sase bundle back under its ceiling — the unit test "plugin bundles fit their checked-in ceilings" fails on clean bob-plugins master 73292da0: bob-sase main.js is 92976 bytes, ceiling 81958. This phase does not touch bob-sase. No task bead found that tracks it.

[2026-12-22T09:03:07Z · bob-cli-12d.1.2] PROPOSED FOLLOW-UP: Fix the editor CPU perf test for task-structure providers — test-editor-update-cpu-performance.cjs "task-structure providers cache forests and update only dirty visible lines" fails at assert.ok(anatomyRoles.has("link")) in 4 of 4 runs on clean bob-plugins master 73292da0 and in 4 of 4 with this phase applied. It is a wrong or stale role expectation, not a timing budget. No task bead found that tracks it.

[2026-12-22T09:03:15Z · bob-cli-12d.1.2] PROPOSED FOLLOW-UP: Fix a flaky task-status-cycler test — "a pane that opens before the vault write takes the edit itself" in test-task-status-cycler-today-links.cjs failed 7 of 30 runs under load on clean bob-plugins master 73292da0 and 3 of 30 with this phase applied; it passes alone. The link sometimes stays under the FIX pomodoro instead of being struck and moved, so check whether the product has the same race. No task bead found that tracks it.

[2026-12-22T09:03:30Z · bob-cli-12d.1.2] PROPOSED FOLLOW-UP: Honor a custom agents folder on agent chips and the Agent Card — the walk and Open agent card now read agents.folder, but chips, their click opener and the card title still assume agents/. Nothing shows today because the vault uses the default folder.

[2026-12-22T09:03:37Z · bob-cli-12d.1.2] Known failures already tracked: 12 n-create fixtures of preview-walker-footer fail identically on the clean base (bob-cli-sh), and the task-tags parity test can time out while bob-cli compiles cold (bob-cli-10f); it passes 17/17 once compiled.

[2026-12-22T09:04:00Z · bob-cli-12d.1.2] Built the live agent queue (api.agentWalk v1), the a attention push for walkMode v10+, and the a footer panel in bob-ledger-tools 1.191.0. Verified: bob A1-A16 vectors pass through the model, the push and the live plugin; validate (build:check, inventory, manifests) and docs:check pass; unit suite 13,458 tests with 2 failures and perf suite 56 tests with 1 failure, none caused by this phase: the bob-sase ceiling, the task-status-cycler flake and the anatomy link role, the last two reproduced on the clean base and all three noted as follow-ups. All nine a- preview fixtures pass in Chromium, in light and dark at three widths. On the real vault the plugin model and bob walks agree: Agents: 8 to review. bob-ledger-tools is deployed to the apollo vault without force; not checked inside a running Obsidian. The mark and panel stay dark until navigation ships walkMode v10 in bob-cli-12d.1.3.

## Dependencies

- **Depends on:** [bob-cli-12d.1.1](bob-cli-12d.1.1.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-12d.1.3](bob-cli-12d.1.3.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-12d.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-12d.1.2/README.md) | [bob-cli-12d.1.2](bob-cli-12d.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@b8c710d`](https://github.com/bobs-org/bob-plugins/commit/b8c710d07af28655649b01dd26e4433f17985466) | feat(walks): queue the tasks whose agents need Bryan | [bob-cli-12d.1.2](bob-cli-12d.1.2.md) | 2026-12-22 04:04:46 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-129.1.4][1] | Check which walk notes and docs the concurrent agent-walk epic owns before editing Today Walk and Walker Footer | 1 |
| read-by | [agent:bob-cli-12d.1.2][2] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-12d.1.5][3] | Learn what landed before phase 5 reconciliation | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-129.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-12d.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-12d.1.5/README.md

<!-- sase:referenced-by:end -->
