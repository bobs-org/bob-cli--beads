# Bead: bob-cli-183.1.6 — Agent stage and Tags in Obsidian

[Bead Pages](../README.md) / [bob-cli-183.1](bob-cli-183.1.md) / bob-cli-183.1.6

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-183.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-183.plan.md) · **Assignee:** `bob-cli-183.1.6` · **Size:** medium
**Created:** 2026-12-26 16:16:16 EST
**Plan:** [202612/agent\_task\_today\_links\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_task_today_links_1.md)

## Description

task_card: show the link and any new block ID before Enter, ask bob to add the link after the edit, handle inbox tasks, and update the `#agent` tooltip.

## Notes

[2026-12-27T04:33:53Z · bob-cli-183.1.6] PROPOSED FOLLOW-UP: The Tags stage's footer hint does not follow a toggle — in bob-plugins 354-picker-task-card-tags-stage.js, refreshTaskCardTagsStageModel repaints only the results once resultsEl exists, so the footer keeps saying there is nothing to apply after a tag is toggled on. Same code on clean fcf02067, so it predates this phase. Bug, small.

[2026-12-27T04:34:01Z · bob-cli-183.1.6] PROPOSED FOLLOW-UP: Restore athena's live ~/.config/bob/config.yml — since 2026-12-26 22:34:24 it holds only one line of test JSON (relations labels, 251 bytes) instead of the 480-line managed file. Likely cause: bob-plugins scripts/agent-waits-harness.cjs run directly before 5e007792 (22:40) made it load hermetic-bob-env.cjs; that guard is in place, but nothing restored the file. Until then every bob on athena runs without its settings (plugins.sync, notes, gcal, agent_card and so on), and 'bob plugins sync' exits 2. Not touched here, because it is the user's own dotfile: Bryan can review with 'chezmoi diff ~/.config/bob/config.yml' and restore with 'chezmoi apply ~/.config/bob/config.yml'. This phase deployed with BOB_CONFIG_FILE naming the chezmoi checkout's copy.

## Dependencies

- **Depends on:** [bob-cli-183.1.1](bob-cli-183.1.1.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [bob-cli-183.1.7](bob-cli-183.1.7.md) ◐ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-183.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.6/README.md) | [bob-cli-183.1.6](bob-cli-183.1.6.md) | 0 |
