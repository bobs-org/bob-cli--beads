# Bead: bob-cli-16u.1.10 — Show task changes in Obsidian

[Bead Pages](../README.md) / [bob-cli-16u.1](bob-cli-16u.1.md) / bob-cli-16u.1.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-16u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-16u.plan.md) · **Assignee:** `bob-cli-16u.1.10` · **Size:** medium
**Created:** 2026-12-25 10:16:23 EST · **Closed:** 2026-12-25 14:06:49 EST
**Plan:** [202612/bob\_task\_live\_updates.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_task_live_updates.md)

## Description

marks: in bob-plugins, draw the pencil on the agent chip, the Task changes row on the Agent Card, and move Checking from 3 to 25 minutes.

## Notes

[2026-12-25T19:05:43Z · bob-cli-16u.1.10] Screenshots from a scratch vault in real Obsidian, light over dark. Read, plain chip: 🔒 chip-read.png · on the bead but unread, muted pencil: 🔒 chip-unread.png · not sent, amber: 🔒 chip-not-sent.png · missed, amber: 🔒 chip-missed.png · the Agent Card's Task changes row: 🔒 agent-card-row.png · a phone's width: 🔒 sheet-narrow.png

[2026-12-25T19:06:09Z · bob-cli-16u.1.10] PROPOSED FOLLOW-UP: the Agent Card shows 'ended' in UTC — agentCardStamp in bob-plugins 142n prints the stamp's own wall clock, but the dispatch host writes ended_at in UTC (100 of 117 stamped notes), so 'ended 18:34' stands next to a Task changes row in local time. Predates this phase.

[2026-12-25T19:06:26Z · bob-cli-16u.1.10] PROPOSED FOLLOW-UP: bob-plugins unit test 'every ledger-tools copy of the task_settle fixtures is byte-identical' fails on the clean trees too — bob-cli 77eacbfde changed tests/fixtures/task_settle/README.md and the bob-ledger-tools copy was not updated. It probably belongs to the open phase bob-cli-16k.1.8, which brings the split sections to the plugins.

[2026-12-25T19:06:49Z · bob-cli-16u.1.10] Chip states, the Agent Card's Task changes row and the 25-minute Checking rule are built in bob-plugins (new fragment 142s) and deployed with bob plugins sync (no -F). Verified: 10 new model/DOM tests plus a dash test; bob-plugins unit suite passes except the task_settle README copy, which also differs on the clean trees (see follow-up); 66 perf tests, build:check, validate and docs:check pass; a scratch-vault Obsidian run covers every chip state in Live Preview and Reading view, light, dark, forced colors and 390 px, and the pencil clearing when the note changes; the post-sync smoke gate passes; bob-cli sase tool run check passes with docs/agents.md corrected. Not checked: a real dispatched run, because nothing writes the task_changes keys until the reach phase.

## Attachments

- 🔒 agent-card-row.png · image/png · 1800×420 · 109.403 KiB (private attachment)
- 🔒 chip-missed.png · image/png · 1360×128 · 84.6035 KiB (private attachment)
- 🔒 chip-not-sent.png · image/png · 1360×128 · 90.9697 KiB (private attachment)
- 🔒 chip-read.png · image/png · 1360×128 · 70.5889 KiB (private attachment)
- 🔒 chip-unread.png · image/png · 1360×128 · 75.5674 KiB (private attachment)
- 🔒 sheet-narrow.png · image/png · 1560×800 · 230.621 KiB (private attachment)

## Dependencies

- **Blocks:** [bob-cli-16u.1.12](bob-cli-16u.1.12.md) ✓ · ⧖ 2026-12-25
- **Blocks:** [bob-cli-16u.1.13](bob-cli-16u.1.13.md) ✓ · ⧖ 2026-12-25
- **Depends on:** [bob-cli-16u.1.6](bob-cli-16u.1.6.md) ✓ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-16u.1.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.10/README.md) | [bob-cli-16u.1.10](bob-cli-16u.1.10.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`11578c9`](https://github.com/bobs-org/bob-cli/commit/11578c97cc0a46bd47856f2193ee0802f54230e4) | docs(agents): describe the task-change marks and the 25-minute Checking rule | [bob-cli-16u.1.10](bob-cli-16u.1.10.md) | 2026-12-25 14:08:49 EST |
| bob-plugins | [`bob-plugins@cbb0885`](https://github.com/bobs-org/bob-plugins/commit/cbb0885b225eb8406716c89d54d00c7c2a2d318d) | feat(ledger-tools): show when an agent has not read a changed task | [bob-cli-16u.1.10](bob-cli-16u.1.10.md) | 2026-12-25 14:16:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16u.1.10][1] | Check for changes or notes before closing | 4 |
| read-by | [agent:bob-cli-16u.1.11][2] | Hand-off notes that the lane phase builds on | 1 |
| read-by | [agent:bob-cli-16u.1.12][3] | Hand-off notes on Obsidian task change display | 1 |
| read-by | [agent:bob-cli-16u.1.13][4] | Check what the plugin phase deployed and what the rollout phase expects from quiet | 1 |
| read-by | [agent:bob-cli-16u.1.14][5] | Rollout needs what this phase shipped and left off | 1 |
| read-by | [agent:bob-cli-16u.1.6][6] | Consumer of the task-change facts | 1 |
| read-by | [agent:bob-cli-16u.1.9][7] | Sibling phase notes that this phase builds on | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.10/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.11.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.12/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.13/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.14.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.6/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.9/README.md

<!-- sase:referenced-by:end -->
