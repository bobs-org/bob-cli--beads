# Bead: bob-cli-1by.1.7 — Update the machines and turn it on

[Bead Pages](../README.md) / [bob-cli-1by.1](bob-cli-1by.1.md) / bob-cli-1by.1.7

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1by.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1by.plan.md) · **Assignee:** `bob-cli-1by.1.7` · **Size:** medium
**Created:** 2027-01-01 18:56:57 EST
**Plan:** [202701/waiting\_agents\_pick\_late.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202701/waiting_agents_pick_late.md)

## Description

turn-on: update bob, sase-bob and the plugins on every machine, confirm the Mac can make `place_task`, turn the switch on in chezmoi, and check the chain.

## Notes

[2027-01-02T11:35:21Z · bob-cli-1by.1.7] Rollout done on athena, apollo and hypnos: bob 0.11.0+14.g4522f1d, sase-bob 0ffb63e (servers and Mac, pulled under the dispatch lock), plugins at 41aa2a8c (15 synced, 0 drift). The pill phase had deployed only on apollo; athena and the Mac were synced here. Mac synced twice, then both servers listed place_task v1. agents.capacity_pacing_waits: true landed in chezmoi a9bf1312 and is applied on all three. Dry runs on each machine: a free draft names a machine, a 'starts after' draft says sase @auto ('picked when it can start'); nothing was written. bob agents place refuses wrong_machine on apollo. Mac latency p95: dry-run-sase-auto-held 24.0 ms (45 lines), 139.6 ms (1,014 lines), budget 150. No real chain has run yet: no task in the vault carries #agent. The Mac's Obsidian has been running since Jan 1 19:41, so it needs a restart to load the new pill. Memory and docs changes go in with the final commit. Left: bob-mac-capture 351faf30 (docs fix) must pass Scripts/macos-ci-check --landed, then close.

## Dependencies

- **Depends on:** [bob-cli-1by.1.4](bob-cli-1by.1.4.md) ✓ · ⧖ 2027-01-01
- **Depends on:** [bob-cli-1by.1.5](bob-cli-1by.1.5.md) ✓ · ⧖ 2027-01-01
- **Depends on:** [bob-cli-1by.1.6](bob-cli-1by.1.6.md) ✓ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1by.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1by.1.7.md) | [bob-cli-1by.1.7](bob-cli-1by.1.7.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@351faf3`](https://github.com/bobs-org/bob-mac-capture/commit/351faf3014b4eff27c79c1175dda23dc40ebdf61) | docs(recipes): say when a saved task keeps \`auto\` | [bob-cli-1by.1.7](bob-cli-1by.1.7.md) | 2027-01-02 06:23:15 EST |
| chezmoi | [`chezmoi@a9bf131`](https://github.com/bbugyi200/dotfiles/commit/a9bf131232ff38f62ff62af3597e41793788568b) | feat(bob): keep \`sase @auto\` for agents that cannot start yet | [bob-cli-1by.1.7](bob-cli-1by.1.7.md) | 2027-01-02 06:28:07 EST |
| bob-cli | [`dc4b9bd`](https://github.com/bobs-org/bob-cli/commit/dc4b9bd387fb9874122fd4c88dea806ab27aef5f) | docs(memory): record that waiting agents pick their machine late | [bob-cli-1by.1.7](bob-cli-1by.1.7.md) | 2027-01-02 06:36:19 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1by.1.7][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1by.1.7.md

<!-- sase:referenced-by:end -->
