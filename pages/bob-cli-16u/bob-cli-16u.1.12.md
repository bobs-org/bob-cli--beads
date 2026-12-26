# Bead: bob-cli-16u.1.12 — Sync the Mac when an agent's task was edited

[Bead Pages](../README.md) / [bob-cli-16u.1](bob-cli-16u.1.md) / bob-cli-16u.1.12

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-16u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-16u.plan.md) · **Assignee:** `bob-cli-16u.1.12` · **Size:** small
**Created:** 2026-12-25 10:16:24 EST · **Closed:** 2026-12-25 19:08:51 EST
**Plan:** [202612/bob\_task\_live\_updates.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_task_live_updates.md)

## Description

early_sync: in bob-plugins, run bob vault-sync five seconds after the last edit of a task that has #agent or a live agent, behind a plugin setting.

## Notes

[2026-12-26T00:08:45Z · bob-cli-16u.1.12] HANDOFF for prove: (1) The Mac needs its own `bob plugins sync` once this commit is on bob-plugins master, then an Obsidian reload; look for bob-ledger-tools 1.217.0. This phase deployed to the vault on athena only. (2) It is on by default there: Bob Ledger Tools settings, "Sync agent tasks after edits" (syncAgentTaskEdits in the plugin data.json, which each computer keeps for itself). Phones and tablets do not show it. (3) A failed or busy early sync only leaves a console.debug line. (4) The five seconds count from the last save, and Obsidian saves up to 2 s after the last key; in the scratch run the sync began 6.2 s after the last key. Saved to pushed on the real Mac is not measured. (5) A task counts when it is open with #agent or links an unfinished dispatch run. A run bound by hand does not count, because the bridge sends it no edits. (6) Changes a sync brings in look like edits and can cost one more sync that finds no work.

[2026-12-26T00:08:51Z · bob-cli-16u.1.12] Bob Ledger Tools 1.217.0 runs bob vault-sync -q five seconds after the last saved edit of a task with #agent or an unfinished dispatch run, whole block included, never two at once and at most one per 10 s, behind a setting that is on by default and absent on phones. Verified: 13 new unit tests on a fake clock (a minute of typing gives one sync, other tasks give none, spacing, busy/failed/missing bob, setting, startup, unsaved text, unload), which catch all 15 usable planted bugs; a new run in real Obsidian with real keys, a real bob and a scratch Git remote (one sync 6.2 s after the last key, text on the remote 0.2 s later, none for another task or with the setting off). bob-plugins: build, build:check, validate, all 14726 unit tests without a failure, 66 perf tests, docs:check. bob-cli: sase tool run check, after one docs paragraph in vault-git-sync.md. The startup scan guard went from 3 to 4 linear scans; the new one takes 50-90 ms over 10,000 notes. Deployed on athena with bob plugins sync, no -F, and the post-sync smoke gate passes. Not done: deploy and timing on the real Mac, noted for prove.

## Dependencies

- **Depends on:** [bob-cli-16u.1.10](bob-cli-16u.1.10.md) ✓ · ⧖ 2026-12-25
- **Depends on:** [bob-cli-16u.1.11](bob-cli-16u.1.11.md) ✓ · ⧖ 2026-12-25
- **Blocks:** [bob-cli-16u.1.14](bob-cli-16u.1.14.md) ◐ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-16u.1.12](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.12/README.md) | [bob-cli-16u.1.12](bob-cli-16u.1.12.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`8433e3b`](https://github.com/bobs-org/bob-cli/commit/8433e3b297f0cb0146b456f816cbacd3b6cf0a2f) | docs(vault-sync): describe the early sync from Obsidian | [bob-cli-16u.1.12](bob-cli-16u.1.12.md) | 2026-12-25 19:09:55 EST |
| bob-plugins | [`bob-plugins@fb6fde0`](https://github.com/bobs-org/bob-plugins/commit/fb6fde07ea3c90bdedaeaebfe82fed8d5371219c) | feat(ledger-tools): sync the vault right after an agent's task is edited | [bob-cli-16u.1.12](bob-cli-16u.1.12.md) | 2026-12-25 19:10:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16u.1.11][1] | Hand-off notes that the lane phase builds on | 1 |
| read-by | [agent:bob-cli-16u.1.12][2] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-16u.1.13][3] | Check whether a sibling sase-bob phase changes the ledger schema or the deployed plugins | 1 |
| read-by | [agent:bob-cli-16u.1.14][4] | Rollout needs what this phase shipped and left off | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.11.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.12/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.13/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.14.md

<!-- sase:referenced-by:end -->
