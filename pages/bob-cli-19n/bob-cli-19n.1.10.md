# Bead: bob-cli-19n.1.10 — Capacity at the far right of the Obsidian footer

[Bead Pages](../README.md) / [bob-cli-19n.1](bob-cli-19n.1.md) / bob-cli-19n.1.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.plan.md) · **Assignee:** `bob-cli-19n.1.10` · **Size:** medium
**Created:** 2026-12-28 15:50:56 EST · **Closed:** 2026-12-28 23:45:25 EST
**Plan:** [202612/machine\_capacity\_glance.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/machine_capacity_glance.md)

## Description

footer: add the Bob Ledger Tools status bar item with its hover, click and refresh rules, plus a small versioned API for other Bob plugins.

## Notes

[2026-12-29T04:44:58Z · bob-cli-19n.1.10] API for the task_card phase: plugin "bob-ledger-tools" 1.232.0 exposes api.machineCapacity v1: rows() (frozen, agents.machines order; name, label, hue, status, tone, glance, fill, headline, detail, note, used, limit, free, room, queued, asOf, staleAt) and onChange(listener) -> unsubscribe. A row past stale_at already reads tone "unknown", so say nothing when tone is unknown. Reading never starts a request. Docs: bob-plugins docs/develop/plugin-apis.md, machineCapacity v1.

[2026-12-29T04:45:08Z · bob-cli-19n.1.10] PROPOSED FOLLOW-UP: bob-plugins editor-update CPU budget fails on apollo on the clean base too — "synthetic editor updates fit CPU budgets": cursor best 6.4-9.7 ms vs a 6.5 ms budget and typing 12.4-17.2 vs 12.5, same range on base and on this change in three alternating runs; api.taskLinks typed keystroke p95 also sits at its 12 ms limit (13.0 on base).

[2026-12-29T04:45:25Z · bob-cli-19n.1.10] Bob Ledger Tools 1.232.0: bob-capacity item at the far right of the status bar, hover, popover (click, keyboard, command "Show machine capacity"), refresh rules, api.machineCapacity v1, docs/machine-capacity.md. Also capped the status bar at the window width so the review footer sheds words instead of running off the left edge. Verified: 14 unit tests plus offline e2e contract; real Obsidian on athena with a stub bob, 12 looks (light, dark, forced colors; wide, narrow; every tone; contrast >= 4.5) and 4 flows (mouse+hover, keyboard, command+old bob, cramped walk footer), screenshots read; a bob built from da31297bd decoded live, empty and config_invalid. Full unit suite: only failure left is the task-tags fallback parity (bob-cli-18x), same on base. test:perf: two CPU budgets miss on base too (see note). walker-footer e2e fails on base too (bob-cli-p5). docs:check, build:check and validate pass. Deployed with bob plugins sync; the installed bob 0.10.0+348 has no capacity command, so the item stays hidden in the live vault until bob is updated.

## Dependencies

- **Blocks:** [bob-cli-19n.1.11](bob-cli-19n.1.11.md) ✓ · ⧖ 2026-12-28
- **Depends on:** [bob-cli-19n.1.5](bob-cli-19n.1.5.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-19n.1.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.10/README.md) | [bob-cli-19n.1.10](bob-cli-19n.1.10.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@36f4009`](https://github.com/bobs-org/bob-plugins/commit/36f4009609479b56c0097ef4fda64147a4af2619) | feat(ledger-tools): show each machine's free agent room in the footer | [bob-cli-19n.1.10](bob-cli-19n.1.10.md) | 2026-12-28 23:46:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19n.1.10][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-19n.1.11][2] | Inspect predecessor phase 10 (Obsidian footer API) notes and completion details | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.10/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.11/README.md

<!-- sase:referenced-by:end -->
