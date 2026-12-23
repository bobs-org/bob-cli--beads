# Bead: bob-cli-13q.1.12 — Drill a real conflict end to end and turn the queue on

[Bead Pages](../README.md) / [bob-cli-13q.1](bob-cli-13q.1.md) / bob-cli-13q.1.12

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13q--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.md) · **Assignee:** `bob-cli-13q.1.12` · **Size:** medium
**Created:** 2026-12-22 18:33:42 EST
**Plan:** [202612/conflict\_recovery.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/conflict_recovery.md)

## Description

prove: Drill conflict recovery and delivery in three clones, stage the plugin and server config in a safe order, finish the docs and apply accepted memory decisions.

## Notes

[2026-12-23T15:04:42Z · bob-cli-13q.1.12] Drill, docs and memory are done and checked. The three-clone drill (tests/cli/conflict_drill.rs) passes 3 of 3. just lint, just test, just package-check and just docs-check pass. In bob-plugins, the conflict and conflict-marks e2e scripts pass in real Obsidian, including undo after the card closes and a new stopped-sync scenario; npm run validate and docs:check pass. The four accepted memory decisions are applied and no other memory note was edited.

[2026-12-23T15:04:49Z · bob-cli-13q.1.12] Found while previewing the deploy: the live vault .gitignore has no .obsidian/plugins/bob-conflicts/ line, and its rules re-include .js, .json and .css under .obsidian. Deploying now would make vault sync commit the plugin files and spread them to every host. Agents do not edit the vault, so a gate asks Bryan to approve that one line. Until it is answered, bob-conflicts is NOT in plugins.sync and the plugin is not deployed. Also held for the gate follow-up: the bob-mac-capture queue.json fixture refresh. Its copy there is stale; portable-check passed with the refreshed file, and holding it means the macOS CI check runs once.

[2026-12-23T15:04:54Z · bob-cli-13q.1.12] PROPOSED FOLLOW-UP: Turn on queued delivery (notes.servers) once the hosts are updated — athena, apollo and the Mac all run bob 0.10.0+200.g2152ba1, which predates a9c365192 (dispatch queueing) and 06be4c18d (reading-task queueing), and no machine is enrolled. Remaining, in the order of docs/vault-git-sync.md "Turning it on": update bob on all three, run bob vault-sync enroll on the Mac, let two syncs pass, check with bob vault-sync status on both servers that note_queue lists anchor_task, claim_task, refuse_task and insert_reading, then uncomment notes.servers in chezmoi home/dot_config/bob/config.yml. Bryan also enables Bob Conflicts under Community plugins.

[2026-12-23T15:17:33Z · bob-cli-13q.1.12--1] Bryan approved the vault ignore line. It is committed by vault sync and present on athena, apollo and the Mac. Landing this turn: bob-conflicts in chezmoi plugins.sync, and the refreshed bob-mac-capture queue.json fixture (just portable-check: 3982 tests, 0 failures). Remaining: macOS CI result, chezmoi update, plugin deploy on athena. Run bob plugins sync from the linked bob-plugins checkout, not the default ~/projects one: that is 303 commits behind with a local edit, and the sync refuses it. Nothing deploys plugins on the Mac automatically, so Bryan needs chezmoi update and bob plugins sync there before enabling Bob Conflicts. All three hosts still run bob 0.10.0+200.g2152ba1, so notes.servers stays off (note #3).

## Dependencies

- **Depends on:** [bob-cli-13q.1.11](bob-cli-13q.1.11.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13q.1.7](bob-cli-13q.1.7.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13q.1.8](bob-cli-13q.1.8.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13q.1.12](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.1.12.md) | [bob-cli-13q.1.12](bob-cli-13q.1.12.md) | 5 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d7aec41`](https://github.com/bobs-org/bob-cli/commit/d7aec417e48870d55cf725ca89e85d3341cc3a7d) | docs(conflicts): drill sync conflicts and rewrite the recovery guide | [bob-cli-13q.1.12](bob-cli-13q.1.12.md) | 2026-12-23 10:05:47 EST |
| bob-plugins | [`bob-plugins@d276ef3`](https://github.com/bobs-org/bob-plugins/commit/d276ef3ca9f1d3bc5187ec1cc53b7f11e404be50) | test(conflicts): cover a stopped sync with no open conflicts | [bob-cli-13q.1.12](bob-cli-13q.1.12.md) | 2026-12-23 10:06:20 EST |
| chezmoi | [`chezmoi@57de680`](https://github.com/bbugyi200/dotfiles/commit/57de680848cf935c1ce6e86a024c5bfb7c924b4d) | docs(bob): describe vault block merges and the note queue | [bob-cli-13q.1.12](bob-cli-13q.1.12.md) | 2026-12-23 10:07:00 EST |
| bob-mac-capture | [`bob-mac-capture@64cdb5b`](https://github.com/bobs-org/bob-mac-capture/commit/64cdb5b747c0d8ee0ac1a049cb2cdedb56715a6f) | test(conflicts): refresh the conflict list fixture from bob-cli | [bob-cli-13q.1.12](bob-cli-13q.1.12.md) | 2026-12-23 10:18:24 EST |
| chezmoi | [`chezmoi@12586bc`](https://github.com/bbugyi200/dotfiles/commit/12586bcfb47b9674471101b58c3ed505faac6d92) | feat(bob): deploy the Bob Conflicts plugin | [bob-cli-13q.1.12](bob-cli-13q.1.12.md) | 2026-12-23 10:19:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13q.1.11][1] | Boundary with the next phase | 2 |
| read-by | [agent:bob-cli-13q.1.12][2] | Check notes before adding mine | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.11/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.1.12.md

<!-- sase:referenced-by:end -->
