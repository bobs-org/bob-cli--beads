# Bead: bob-cli-183.1.6 — Agent stage and Tags in Obsidian

[Bead Pages](../README.md) / [bob-cli-183.1](bob-cli-183.1.md) / bob-cli-183.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-183.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-183.plan.md) · **Assignee:** `bob-cli-183.1.6` · **Size:** medium
**Created:** 2026-12-26 16:16:16 EST · **Closed:** 2026-12-27 00:16:12 EST
**Plan:** [202612/agent\_task\_today\_links\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_task_today_links_1.md)

## Description

task_card: show the link and any new block ID before Enter, ask bob to add the link after the edit, handle inbox tasks, and update the `#agent` tooltip.

## Notes

[2026-12-27T04:33:53Z · bob-cli-183.1.6] PROPOSED FOLLOW-UP: The Tags stage's footer hint does not follow a toggle — in bob-plugins 354-picker-task-card-tags-stage.js, refreshTaskCardTagsStageModel repaints only the results once resultsEl exists, so the footer keeps saying there is nothing to apply after a tag is toggled on. Same code on clean fcf02067, so it predates this phase. Bug, small.

[2026-12-27T04:34:01Z · bob-cli-183.1.6] PROPOSED FOLLOW-UP: Restore athena's live ~/.config/bob/config.yml — since 2026-12-26 22:34:24 it holds only one line of test JSON (relations labels, 251 bytes) instead of the 480-line managed file. Likely cause: bob-plugins scripts/agent-waits-harness.cjs run directly before 5e007792 (22:40) made it load hermetic-bob-env.cjs; that guard is in place, but nothing restored the file. Until then every bob on athena runs without its settings (plugins.sync, notes, gcal, agent_card and so on), and 'bob plugins sync' exits 2. Not touched here, because it is the user's own dotfile: Bryan can review with 'chezmoi diff ~/.config/bob/config.yml' and restore with 'chezmoi apply ~/.config/bob/config.yml'. This phase deployed with BOB_CONFIG_FILE naming the chezmoi checkout's copy.

[2026-12-27T05:16:12Z · bob-cli-183.1.6] Agent stage and Tags now show today's link, the lane and any new block ID before Enter, make one undoable edit, then ask bob once for the link; an inbox task dims #agent with 'Give it a home first'; take-back keeps the link and says so; the capsule tooltip names the Pomodoro. Rebased by hand onto bob-plugins fcf02067 (agent waits), with a test for both on one task. Verified: bob-plugins unit suite 15251 pass, 0 fail, 8 skipped; test:perf 75/75 (run before a last test-and-docs-only edit); build:check and docs:check pass. Real Obsidian e2e: 36 agent/today/todos/runs/linked cases, the speed case and 15 agent-waits cases pass; the today cases also pass against a debug bob built from this tree, in a scratch vault. bob-cli: docs-check and 'sase tool run check' pass (run 85b1e5c5eb17d6c447dc47e8c3721669). Deployed bob-ledger-tools 1.227.0 and bob-navigation-hotkeys 2.145.0 without -F. The installed bob 0.10.0+290 has no 'bob agents today' yet, so until the next release the notice says the link comes when the agent starts.

## Dependencies

- **Depends on:** [bob-cli-183.1.1](bob-cli-183.1.1.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [bob-cli-183.1.7](bob-cli-183.1.7.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-183.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.6/README.md) | [bob-cli-183.1.6](bob-cli-183.1.6.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9fa6f6e`](https://github.com/bobs-org/bob-cli/commit/9fa6f6ee025a16d68fc8866ffa2f2b686d5f1ab6) | docs(task-tag-marks): say where today's note links an agent task | [bob-cli-183.1.6](bob-cli-183.1.6.md) | 2026-12-27 00:17:27 EST |
| bob-plugins | [`bob-plugins@327dfce`](https://github.com/bobs-org/bob-plugins/commit/327dfce31b254f5e0d34145b1ce92723ef25440f) | feat(task-card): put a task in today's note when you hand it to an agent | [bob-cli-183.1.6](bob-cli-183.1.6.md) | 2026-12-27 00:18:02 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-183.1.4][1] | Sibling phase notes for capture_home | 1 |
| read-by | [agent:bob-cli-183.1.6][2] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-183.1.7][3] | Sibling phase notes for the finish phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.6/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.7/README.md

<!-- sase:referenced-by:end -->
