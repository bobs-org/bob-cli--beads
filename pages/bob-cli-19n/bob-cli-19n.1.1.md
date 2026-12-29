# Bead: bob-cli-19n.1.1 — Set apollo's configured capacity to 10

[Bead Pages](../README.md) / [bob-cli-19n.1](bob-cli-19n.1.md) / bob-cli-19n.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.plan.md) · **Assignee:** `bob-cli-19n.1.1` · **Size:** small
**Created:** 2026-12-28 15:50:52 EST · **Closed:** 2026-12-28 16:16:25 EST
**Plan:** [202612/machine\_capacity\_glance.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/machine_capacity_glance.md)

## Description

apollo_capacity: set max_running_agents to 10 in apollo's chezmoi config, apply it, and tell Bryan that the saved limit of 5 can now be cleared.

## Notes

[2026-12-28T21:16:25Z · bob-cli-19n.1.1--1] Committed chezmoi 0219e07e0824c3aed66765571e828e0672eb97fd (feat(apollo): set max_running_agents to 10) on origin/master and applied on apollo via chezmoi update -a --force. Verified ~/.config/sase/sase_apollo.yml contains max_running_agents: 10, sase config layers lists max_running_agents under overlay:sase_apollo.yml, and sase agent load -j on apollo reports limit.configured_limit: 10 with effective_limit: 5.0 and limit.temporary_override.limit: 5 intact (override untouched). Verified no --epic-symbol entries. Sent SASE notification 7ab71a5e-29ee-4295-82c7-c5ff4ce9fe5e (sender bob-cli-19n.1.1, dedup key apollo-capacity-10) notifying Bryan that the saved TUI limit of 5 can now be cleared with Ctrl+R in Launch Control.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-19n.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.1.1.md) | [bob-cli-19n.1.1](bob-cli-19n.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@0219e07`](https://github.com/bbugyi200/dotfiles/commit/0219e07e0824c3aed66765571e828e0672eb97fd) | feat(apollo): set max\_running\_agents to 10 | [bob-cli-19n.1.1](bob-cli-19n.1.1.md) | 2026-12-28 16:09:22 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19n.1.3][1] | Check prior phase notes per epic plan | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.3/README.md

<!-- sase:referenced-by:end -->
