# Bead: bob-cli-16k.1.8 — Three lane sections in the Obsidian plugins

[Bead Pages](../README.md) / [bob-cli-16k.1](bob-cli-16k.1.md) / bob-cli-16k.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16k--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-16k.md) · **Assignee:** `bob-cli-16k.1.8` · **Size:** medium
**Created:** 2026-12-25 08:28:31 EST · **Closed:** 2026-12-25 15:33:33 EST
**Plan:** [202612/better\_review\_lane.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/better_review_lane.md)

## Description

sections_plugins: bring the plugins' copy of the grouping code to the same rules and vectors, with live agent facts, and teach the open-line keys the new headings.

## Notes

[2026-12-25T20:33:09Z · bob-cli-16k.1.8] PROPOSED FOLLOW-UP: O on a task in a later topic of ## Tasks opens at the intake instead of above the task — openLineEnclosingGroup in task-status-cycler (src/199b-open-line-plan.js) walks up to any earlier group heading, so with "### Blocked" followed by "### Topic", a task under Topic counts as grouped. It should accept only a heading that contains the task. This predates the lane sections and happens with the old titles too.

[2026-12-25T20:33:24Z · bob-cli-16k.1.8] HANDOFF for rollout (bob-cli-16k.1.9): both plugins are deployed to the vault on apollo with the switch still absent, so notes keep their sections. Distinctive markers: "reviewLanePlacement" in bob-ledger-tools main.js (1.215.0) and "OPEN_LINE_LANE_TITLES" in task-status-cycler main.js (1.73.0). Obsidian must reload to run them; after that, a change to plan.split_lane_sections is picked up within a minute, or when a delayed settle fires. Navigation Hotkeys needed no change here.

[2026-12-25T20:33:33Z · bob-cli-16k.1.8] Ledger Tools settles into Review, In Progress and Next by the same rules as bob: all 48 shared vectors pass, and the fixture files are identical to bob-cli. plan.split_lane_sections is read through the shared config reader outside the transform; no taskSettle call touches the disk; missing, damaged, unindexed or unknown-state agent notes keep a task where it is. The status cycler treats the new titles as groups only below a Tasks heading. Checked: build, validate, docs:check, the whole unit suite, and in real Obsidian on athena the startup smoke, task-cycle-settle and task-settle-undo, with new cases for conversion, an agent change during the delay, caret and Ctrl+O, one undo for staged and joined gestures, and a separate undo when history cannot join. Two test failures also happen on the untouched base: the today-links pane flake (bob-cli-12q) and the CPU budget test (bob-cli-w5). Deployed with bob plugins sync, no -F; the post-sync smoke gate was not run because apollo has no Obsidian.

## Dependencies

- **Depends on:** [bob-cli-16k.1.5](bob-cli-16k.1.5.md) ✓ · ⧖ 2026-12-25
- **Depends on:** [bob-cli-16k.1.6](bob-cli-16k.1.6.md) ✓ · ⧖ 2026-12-25
- **Blocks:** [bob-cli-16k.1.9](bob-cli-16k.1.9.md) ◐ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-16k.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.8/README.md) | [bob-cli-16k.1.8](bob-cli-16k.1.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@298b48a`](https://github.com/bobs-org/bob-plugins/commit/298b48a2613b1f686f22aed93b448f9d5bdfe71f) | feat(plugins): settle tasks into Review, In Progress and Next sections | [bob-cli-16k.1.8](bob-cli-16k.1.8.md) | 2026-12-25 15:34:20 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16k.1.7][1] | See whether the plugin phase already relies on contract names | 1 |
| read-by | [agent:bob-cli-16k.1.8][2] | Check for changes before closing | 2 |
| read-by | [agent:bob-cli-16l.1.4][3] | See whether this phase already ports the task_settle fixtures | 1 |
| read-by | [agent:bob-cli-16u.1.10][4] | Confirm this phase owns the task_settle fixture port | 1 |
| read-by | [agent:bob-cli-16u.1.12][5] | Whether the landed split-section plugins may be deployed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.7/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.8/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16u.1.10/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16u.1.12/README.md

<!-- sase:referenced-by:end -->
