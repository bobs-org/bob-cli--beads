# Bead: bob-cli-19n.1.11 — The Task Card shows room for the chosen machine

[Bead Pages](../README.md) / [bob-cli-19n.1](bob-cli-19n.1.md) / bob-cli-19n.1.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.plan.md) · **Assignee:** `bob-cli-19n.1.11` · **Size:** small
**Created:** 2026-12-28 15:50:57 EST · **Closed:** 2026-12-29 00:15:42 EST
**Plan:** [202612/machine\_capacity\_glance.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/machine_capacity_glance.md)

## Description

task_card: show the free count beside the machine in the Task Card's Agent stage, read from the footer's API.

## Notes

[2026-12-29T05:05:49Z · bob-cli-19n.1.11] PROPOSED FOLLOW-UP: bob-plugins test:unit hit two pre-existing unrelated failures already tracked by task beads — (1) bob-cli-10f / bob-cli-18x: scripts/test-ledger-tools-task-tags.cjs:180 timed out at 300 s spawning cargo run -- tags -f json under host compile contention; (2) bob-cli-12q: scripts/test-task-status-cycler-today-links.cjs:435 ("a pane that opens before the vault write takes the edit itself") flaked once under the full parallel unit run and passed 24/24 immediately on standalone rerun.

[2026-12-29T05:08:44Z · bob-cli-19n.1.11] PROPOSED FOLLOW-UP: bob-cli-w5 — bob-plugins test:perf "synthetic editor updates fit CPU budgets (typing vs cursor)" exceeded its legacy 12.5/6.5 ms CPU budget on apollo under load (typing best 16.62 ms, cursor best 8.45 ms; ledger+chips extensions only, unrelated to bob-navigation-hotkeys, same pre-existing failure noted on bob-cli-19n.1.10); all other 74/75 perf tests passed.

[2026-12-29T05:15:42Z · bob-cli-19n.1.11] Implemented live chosen-machine capacity in the Task Card Agent stage (bob-plugins, bob-navigation-hotkeys 2.148.0 -> 2.149.0): reads bob-ledger-tools api.machineCapacity v1 (rows/onChange), displays '· <headline>' (1 free / 0 free / blocked) beside the chosen machine pill, stays blank when the API is absent, the machine is unknown, or tone is unknown (including past stale_at), updates a dedicated capacity DOM region in place so live onChange refreshes never move cursor, selection, or focus and unsubscribe on close, and never blocks launch on 0 free or blocked machines. Updated docs/task-card.md and regenerated docs inventory; added 6 stage/unit/expiry tests. Verified: npm run build, npm run validate (15/15 manifests), targeted tests (174/174 agent/capacity/bundle/build; 583/583 task-card/agent nav; obsidian-task-card-agent-e2e --self-test), full npm run docs:check (all gates green, 449 passed / 1 skipped), full test:unit (15,602 passed, 9 skipped; 2 pre-existing unrelated failures tracked by bob-cli-10f/bob-cli-18x and bob-cli-12q recorded in note #1), full test:perf (74/75 passed; 1 pre-existing unrelated failure tracked by bob-cli-w5 recorded in note #2), synced via bob plugins sync (bob-navigation-hotkeys 2.149.0 synced enabled), and verified no --epic-symbol entries.

## Dependencies

- **Depends on:** [bob-cli-19n.1.10](bob-cli-19n.1.10.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-19n.1.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.11/README.md) | [bob-cli-19n.1.11](bob-cli-19n.1.11.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@e58ba04`](https://github.com/bobs-org/bob-plugins/commit/e58ba042c4ce75256d0f79db5764e045f99b5b2d) | feat(navigation-hotkeys): show chosen machine's free agent room in Task Card | [bob-cli-19n.1.11](bob-cli-19n.1.11.md) | 2026-12-29 00:17:28 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19n.1.10][1] | Align footer wording and API with sibling phases | 1 |
| read-by | [agent:bob-cli-19n.1.11][2] | Need the phase scope and design file | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.10/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.11/README.md

<!-- sase:referenced-by:end -->
