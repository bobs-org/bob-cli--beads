# Bead: bob-cli-1l.3 — Rebuild the remote vault with exclusions preconfigured

[Bead Pages](../README.md) / [bob-cli-1l](README.md) / bob-cli-1l.3

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0er](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0er.md) · **Assignee:** `bob-cli-1l.3` · **Size:** medium
**Created:** 2026-08-27 09:54:57 EDT · **Closed:** 2026-08-27 17:32:50 EDT
**Plan:** [202608/restore\_obsidian\_sync.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202608/restore_obsidian_sync.md)

## Description

recover: replace the history-bloated remote vault, seed it from the reconciled tree, and reconnect each device without uploading excluded content.

## Notes

[2026-08-27T15:06:34Z · bob-cli-1l.3] Recover paused before destructive remote replacement: athena service inactive, nightly cron still disabled, no local sync processes; headless CLI can create/setup/configure but exposes no supported remote-delete command. MacBook is reachable but desktop Obsidian is still running, and live MacBook hashes diverged after protect for at least 2026/20260827.md (current mtime 2026-08-27 11:06:05 -0400). Built a non-destructive canonical seed draft at /mnt/hercules/backup/bob-cli-1l3-recover/20260827T150057Z/canonical_seed_full/bob (14,569 files, 4.2G), but it must not be treated as final until the Q5 pause/delete gate is confirmed and the current MacBook delta is reconciled.

[2026-08-27T15:27:11Z · bob-cli-1l.3] Recover still blocked on old-remote hard stop: after the user-selected deleted/retry gate, I polled `ob sync-list-remote` from 2026-08-27T15:18:12Z through 2026-08-27T15:26:10Z and it still returned old remote bob (8a259ad922718b6d8400c1f0e3ba8abe); `ob sync-status --path /home/bryan/bob` still shows athena bound to that remote in bidirectional mode. No sync config, remote, or vault files changed.

[2026-08-27T15:28:34Z · bob-cli-1l.3] Rechecked old-remote hard stop at 2026-08-27T15:27:58Z: `ob sync-list-remote` still returns old remote bob (8a259ad922718b6d8400c1f0e3ba8abe); `ob sync-status --path /home/bryan/bob` still shows athena bound to it in bidirectional mode. Per the user's repeated 'delete and retry' answer (Q1-Q4), no sync config, remote, or vault files were touched. Starting a longer 10-minute poll before rechecking rather than re-asking the same gate question again.

[2026-08-27T15:40:29Z · bob-cli-1l.3--5] Recheck at 2026-08-27T15:38:50Z (post 10-min wait): old Obsidian Sync remote vault bob (8a259ad922718b6d8400c1f0e3ba8abe) is STILL PRESENT in `ob sync-list-remote` output, and /home/bryan/bob sync-status still points at it. Hard stop remains in effect. No sync config, remote, or vault files touched. Starting another sleep-600 wait-and-recheck cycle.

[2026-08-27T15:52:02Z · bob-cli-1l.3--6] Recheck at 2026-08-27T15:50:49Z (post 10-min wait): old Obsidian Sync remote vault bob (8a259ad922718b6d8400c1f0e3ba8abe) is STILL PRESENT in `ob sync-list-remote` output, and /home/bryan/bob sync-status still points at it in bidirectional mode. Hard stop remains in effect. No sync config, remote, or vault files touched. Starting another sleep-600 wait-and-recheck cycle.

[2026-08-27T16:03:38Z · bob-cli-1l.3--7] Recheck at 2026-08-27T16:03:33Z: old remote vault bob (8a259ad922718b6d8400c1f0e3ba8abe) still present in 'ob sync-list-remote' output and still configured as the active sync remote per 'ob sync-status --path /home/bryan/bob'. No sync config, remote, or vault files touched. Starting another wait-and-recheck cycle (sleep 600) instead of re-asking the deletion gate question, per prior Q1-Q4 guidance.

[2026-08-27T16:15:11Z · bob-cli-1l.3--8] Recheck at 2026-08-27T16:15:05Z: old Obsidian Sync remote vault bob (8a259ad922718b6d8400c1f0e3ba8abe) is still present per 'ob sync-list-remote' output. 'ob sync-status --path /home/bryan/bob' still points at this same vault ID (mode: bidirectional, device: athena-headless, file types: image,audio,pdf,video, configs: community-plugin,community-plugin-data,hotkey,appearance,appearance-data, excluded folders: old_lib). Hard stop not yet clear -- no sync config, remote, or vault files were touched. Starting another wait-and-recheck cycle (sleep 600) instead of re-asking the gate question, per prior guidance (Q1-Q4 already answered).

[2026-08-27T16:26:43Z · bob-cli-1l.3--9] Recheck at 2026-08-27T16:26:37Z: old Obsidian Sync remote vault bob (8a259ad922718b6d8400c1f0e3ba8abe) is STILL present in `ob sync-list-remote` output, and `ob sync-status --path /home/bryan/bob` still points at it. Hard stop remains. No sync config/remote/vault changes made. Starting another sleep-600 wait-and-recheck cycle.

[2026-08-27T21:32:50Z · bob-cli-1n.land] Superseded by epic bob-cli-1n (D7). That epic cut the Bob vault over to a git-only sync channel: bob-vault-sync.service is enabled and active on athena, the MacBook LaunchAgent is bootstrapped, ob-sync-bob.service is disabled and inactive, and the Obsidian Sync core plugin is off in the vault config. Rebuilding the remote Obsidian Sync vault, proving its quota headroom, and recording a sub-1 GB Sync footprint policy are no longer the channel this vault uses, so phases .3, .4, and .5 have no remaining purpose. Phases .1 and .2 stay closed as done and their inventory output was reused by bob-cli-1n's reconcile phase. Closed by bob-cli-1n.land.

## Dependencies

- **Depends on:** [bob-cli-1l.2](bob-cli-1l.2.md) ✓ · ⧖ 2026-08-27
- **Blocks:** [bob-cli-1l.4](bob-cli-1l.4.md) ✓ · ⧖ 2026-08-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-1l.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-1l.3.md) | [bob-cli-1l.3](bob-cli-1l.3.md) | 0 |
