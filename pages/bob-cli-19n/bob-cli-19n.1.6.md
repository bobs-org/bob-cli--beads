# Bead: bob-cli-19n.1.6 — Turn it on for athena, apollo and the Mac

[Bead Pages](../README.md) / [bob-cli-19n.1](bob-cli-19n.1.md) / bob-cli-19n.1.6

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.plan.md) · **Assignee:** `bob-cli-19n.1.6` · **Size:** small
**Created:** 2026-12-28 15:50:54 EST
**Plan:** [202612/machine\_capacity\_glance.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/machine_capacity_glance.md)

## Description

rollout: get the new SASE onto all three machines through gates, then commit the chezmoi setting, restart the services and compare each answer with SASE's own count.

## Notes

[2026-12-29T13:29:36Z · bob-cli-19n.1.6] Rollout steps 1-3 verified and baseline scheduler RSS recorded (2026-12-29T13:27:31Z):
- Step 1: sase origin/master=619690193 (includes a6d05f3737), sase-core origin/master=e83db1f5a (includes c24b2d22), sase/sase-core-revision.txt=e83db1f5a.
- Step 2: All three hosts (apollo, athena, mac) already run sase 0.19.0+1060.g619690193 and sase-core-rs 0.47.4+18.ge83db1f5a with sase_gateway supporting --capacity-login/-C and mobile_gateway.capacity_logins loaded; no SASE reinstall needed.
- Step 3: ~/.sase/machine_capacity.json is mode 0600 and fresh (<15s old) on all three hosts; GET /api/v1/capacity returns HTTP 401 unauthorized both locally (127.0.0.1:7629) and from mac over Tailscale HTTPS on all three hosts while capacity_logins is empty.
- Step 4 pre-check: Tailscale owner login matches across apollo, athena, and mac (sha256 prefix f4551a88d12d) and matches the public address already committed in chezmoi.
- Baseline scheduler RSS at 2026-12-29T13:27:31Z:
  * apollo: pid 237061 (started 2026-12-29 13:14:58 UTC, uptime 752s), RSS 155948 KiB (152.3 MiB)
  * athena: pid 344550 (started 2026-12-29 07:57:33 EST / 12:57:33 UTC, uptime 1797s), RSS 256788 KiB (250.8 MiB)
  * mac: pid 31404 (started 2026-12-29 07:57:26 EST / 12:57:26 UTC, uptime 1806s), RSS 17328 KiB (16.9 MiB)
- Blocker before Step 4: apollo / is at ~18.4 GB free (< 20 GiB workspace.repo_clone_min_free_bytes floor) because sase disk reap managed_tmp_reaper skips cleanup on gpg-agent/ssh-agent EACCES (same issue recorded on bob-cli-19n.1.4). Staging custom cleanup gate to reclaim ~7.1 GiB of verified-dead DONE managed_tmp dirs so sase repo open chezmoi can proceed.

## Dependencies

- **Depends on:** [bob-cli-19n.1.3](bob-cli-19n.1.3.md) ✓ · ⧖ 2026-12-28
- **Depends on:** [bob-cli-19n.1.4](bob-cli-19n.1.4.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-19n.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.1.6.md) | [bob-cli-19n.1.6](bob-cli-19n.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@0bad1e9`](https://github.com/bbugyi200/dotfiles/commit/0bad1e9cd592e4a4afd22dd7d01bd374cbce9140) | feat(sase): allow owner Tailscale login for gateway capacity route | [bob-cli-19n.1.6](bob-cli-19n.1.6.md) | 2026-12-29 08:53:02 EST |
