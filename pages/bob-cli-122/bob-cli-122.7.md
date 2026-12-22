# Bead: bob-cli-122.7 — Install everywhere and turn on routing

[Bead Pages](../README.md) / [bob-cli-122](README.md) / bob-cli-122.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.a1.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.a1.plan.md) · **Assignee:** `bob-cli-122.7` · **Size:** small
**Created:** 2026-12-21 16:10:20 EST · **Closed:** 2026-12-21 21:02:31 EST
**Plan:** [202612/agent\_machine\_routing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_machine_routing.md)

## Description

rollout: confirm that all three hosts run the new builds, then commit the chezmoi change that configures both machines and enables intake on apollo.

## Notes

[2026-12-22T02:01:54Z · bob-cli-122.7] FOR SMOKE (122.8): (1) The chezmoi routing commit is pushed by this run's finalizer after the bead closes; confirm agents.machines is in home/dot_config/bob/config.yml on origin/master before the first chezmoi update. Nothing is applied yet on any host: athena, apollo and the Mac still have no agents.machines. Keep the order athena, Mac, apollo. (2) Apollo's dispatch ledger is still in "gate" authority (athena is "approved"). feature_flags.approved_launch alone does not switch it: after apollo's first tick records its baseline, run `sase bob dispatch handoff --check`, then `--apply`, and require status ok and authority approved (sase-bob docs/dispatch.md, Rollout-3). Otherwise apollo opens launch gates instead of launching, which is not apollo_authority = match. (3) Confirm that apollo's bob_dispatch routine really ticks after the apply; I did not test whether the running axe picks up the changed config.

[2026-12-22T02:02:04Z · bob-cli-122.7] PROPOSED FOLLOW-UP: update sase-bob on the Mac — its checkout is 490f3ba, 14 commits behind, and understands only agents-requests v1/v2 while its bob answers v3, so `sase bob doctor` reports 1 error there. Intake is off on the Mac and the plan names only athena and apollo, so I left it alone.

[2026-12-22T02:02:11Z · bob-cli-122.7] PROPOSED FOLLOW-UP: sase-bob still calls dispatch athena-only in src/bob_sase/default_config.yml (lines 22 and 67) and docs/dispatch.md:250, and doctor prints "ships disabled until rollout enables it" for dispatch.routine even on athena, where the tick is enabled.

[2026-12-22T02:02:21Z · bob-cli-122.7] PROPOSED FOLLOW-UP: deploy the machine-aware plugins to the athena vault copy — bob-host-currency exits 1 because athena has bob-ledger-tools 1.187.47 and bob-sase 0.1.0. Nothing runs Obsidian there and the plan requires only the Mac. Apollo's bob-ledger-tools 1.188.0 is covered by the note on 122.9.

[2026-12-22T02:02:31Z · bob-cli-122.7] Hosts: bob on athena, apollo and the Mac contains 203dbe4ad (ownership) and ebf4c6ef (grammar 54), checked with bob-host-currency. The Mac has the clean ab73836a plugin deploy, and Obsidian there started after it. Fast-forwarded sase-bob a517c05 -> f7aca8a on athena and apollo, holding the dispatch lock. Athena ticks were failing (stage_failed, schema 3 vs 2) and now report outcome=ok; doctor has 0 errors on both. Config (chezmoi, committed by the finalizer): agents.machines with athena blue and apollo orange plus gateway URLs, writer still athena; enforcement, modes and gate_id moved to sase.yml; apollo gets the tick, dispatch.enabled, allow_public and approved_launch. daily_caps needs nothing since a517c05 removed the cap. Verified before commit: merged SASE config is identical for athena, changes as intended for apollo, and adds only the shared settings on the Mac; bob in a throwaway vault gives each request one owner on all three hostnames and sends an unknown name to athena; doctor on apollo with the new config has 0 errors and 0 warnings. chezmoi lint-keep-sorted, lint-py, pytest (26) and bashunit (817 passed, 26 skipped) pass. NOT done here: chezmoi update on any host, and any live apollo run; both belong to 122.8. epic-symbols: none.

## Dependencies

- **Depends on:** [bob-cli-122.2](bob-cli-122.2.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [bob-cli-122.3](bob-cli-122.3.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [bob-cli-122.4](bob-cli-122.4.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-122.8](bob-cli-122.8.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-122.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.7/README.md) | [bob-cli-122.7](bob-cli-122.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@659fa3d`](https://github.com/bbugyi200/dotfiles/commit/659fa3d5e0ed58512d8b176db262234f0df5fa66) | feat(bob): route #agent tasks to athena or apollo | [bob-cli-122.7](bob-cli-122.7.md) | 2026-12-21 21:03:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1pl--code][1] | Checking epic overlap and daily_caps decision before landing bob-cli-123 | 2 |
| read-by | [agent:bob-cli-122.11][2] | Check sibling phase notes for rollout state before live drills | 1 |
| read-by | [agent:bob-cli-122.7][3] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-122.8--1][4] | How sase-bob was installed on each host, to repeat it for the fix | 1 |
| read-by | [agent:bob-cli-122.9][5] | Check follow-ups already recorded by sibling phases | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.1pl.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.11.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.7/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.8.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.9/README.md

<!-- sase:referenced-by:end -->
