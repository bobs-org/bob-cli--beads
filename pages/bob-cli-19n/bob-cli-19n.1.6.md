# Bead: bob-cli-19n.1.6 — Turn it on for athena, apollo and the Mac

[Bead Pages](../README.md) / [bob-cli-19n.1](bob-cli-19n.1.md) / bob-cli-19n.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.plan.md) · **Assignee:** `bob-cli-19n.1.6` · **Size:** small
**Created:** 2026-12-28 15:50:54 EST · **Closed:** 2026-12-29 10:07:27 EST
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

[2026-12-29T14:01:26Z · bob-cli-19n.1.6--2] Rollout steps 4-5 verified and fresh post-update scheduler RSS baseline recorded (2026-12-29T14:00:28Z-14:00:33Z):
- Step 4 (chezmoi + gateway restart):
  * Landed chezmoi commit 0bad1e9cd592e4a4afd22dd7d01bd374cbce9140 adding mobile_gateway.capacity_logins (single owner login, sha256 prefix f4551a88d12d) to home/dot_config/sase/sase.yml.
  * Applied chezmoi update -a --force on apollo, athena, and mac (all at 0bad1e9cd592e4a4afd22dd7d01bd374cbce9140); verified ~/.config/sase/sase.yml and load_mobile_gateway_config() load the single expected login hash on all three hosts.
  * Restarted gateway service proc on all three hosts; concurrently at 13:59:12Z-13:59:57Z all three hosts also rolled onto sase 0.19.0+1061.g6806c5d59 (sase-core-rs 0.47.4+18.ge83db1f5a), restarting sase.service / sh.sase.service.
  * Verified active sase_gateway processes all carry --capacity-login (sha256 prefix f4551a88d12d) and machine_capacity.json is mode 0600:
    - apollo: gateway pid 1424422, scheduler pid 1424502 (started 13:59:57Z)
    - athena: gateway pid 3031044, scheduler pid 3031113 (started 13:59:37Z)
    - mac: gateway pid 83415, scheduler pid 83514 (started 13:59:12Z)
- Step 5 (Mac curl /api/v1/capacity vs sase agent load -j within 3.97s window 14:00:28Z-14:00:32Z):
  * athena (sase 0.19.0+1061.g6806c5d59, sase-core-rs 0.47.4+18.ge83db1f5a):
    - GET https://athena.tail297af1.ts.net/api/v1/capacity -> HTTP 200: state=full, used=8.0, limit=8.0, free=0.0, room=0, queued=2, age_seconds=3.94, warnings=[]
    - sase agent load -j (14:00:29.43Z): occupied_capacity=8.0, effective_limit=8.0 (configured_limit=8), waiters=2 -> MATCH
    - audit.jsonl lines: 200 before -> 200 after (delta 0)
  * apollo (sase 0.19.0+1061.g6806c5d59, sase-core-rs 0.47.4+18.ge83db1f5a):
    - GET https://apollo.tail297af1.ts.net/api/v1/capacity -> HTTP 200: state=full, used=5.0, limit=5.0, free=0.0, room=0, queued=1, age_seconds=12.80, warnings=[]
    - sase agent load -j (14:00:29.63Z): occupied_capacity=5.0, effective_limit=5.0 (configured_limit=10, active TUI override=5), waiters=1 -> MATCH
    - audit.jsonl lines: 282 before -> 282 after (delta 0)
  * mac / kellys_mbp (sase 0.19.0+1061.g6806c5d59, sase-core-rs 0.47.4+18.ge83db1f5a):
    - GET https://kellys-macbook-pro.tail297af1.ts.net/api/v1/capacity -> HTTP 200: state=ok, used=0.0, limit=2.0, free=2.0, room=2, queued=0, age_seconds=14.09, warnings=[]
    - sase agent load -j (14:00:29.40Z): occupied_capacity=0.0, effective_limit=2.0 (configured_limit=2), waiters=0 -> MATCH
    - audit.jsonl lines: 204 before -> 204 after (delta 0)
- Step 6 baseline (fresh post-restart schedulers at 2026-12-29T14:00:33Z; prior 13:27:31Z processes were replaced by the 13:59Z sase update; apollo pid 237061 had tracked 155948 -> 158384 KiB over 32m before restart):
  * apollo: pid 1424502 (started 13:59:57Z, uptime 00:42), RSS 142056 KiB (138.7 MiB)
  * athena: pid 3031113 (started 13:59:37Z, uptime 01:00), RSS 215336 KiB (210.3 MiB)
  * mac: pid 83514 (started 13:59:12Z, uptime 01:26), RSS 18512 KiB (18.1 MiB)
- Staging zero-weight 1-hour sleep monitor until >= 2026-12-29T15:01:00Z to capture 1-hour scheduler RSS delta on the live processes and close bob-cli-19n.1.6.

[2026-12-29T15:07:01Z · bob-cli-19n.1.6--3] Rollout step 6 verified after 1 hour on live post-restart schedulers (2026-12-29T15:05:24Z-15:05:37Z, >= 1h after 14:00:33Z baseline):
- Per-machine versions (unchanged across 1h window):
  * apollo: sase 0.19.0+1061.g6806c5d59, sase-core-rs 0.47.4+18.ge83db1f5a
  * athena: sase 0.19.0+1061.g6806c5d59, sase-core-rs 0.47.4+18.ge83db1f5a
  * mac (kellys_mbp): sase 0.19.0+1061.g6806c5d59, sase-core-rs 0.47.4+18.ge83db1f5a
- Scheduler RSS before (14:00:33Z) vs after 1h (15:05:24Z-15:05:33Z) — all PIDs unchanged, 0 restarts, within budget (<=50 MB Mac, <=200 MB servers):
  * apollo: pid 1424502 (started 13:59:57Z, uptime 01:05:28): 142056 KiB (138.7 MiB) -> 159696 KiB (156.0 MiB), delta +17640 KiB (+17.2 MiB / +18.1 MB)
  * athena: pid 3031113 (started 13:59:37Z, uptime 01:05:53): 215336 KiB (210.3 MiB) -> 220060 KiB (214.9 MiB), delta +4724 KiB (+4.6 MiB / +4.8 MB)
  * mac (kellys_mbp): pid 83514 (started 13:59:12Z, uptime 01:06:22): 18512 KiB (18.1 MiB) -> 29456 KiB (28.8 MiB), delta +10944 KiB (+10.7 MiB / +11.2 MB)
- Post-1h /api/v1/capacity sanity check from Mac vs sase agent load -j (15:05:24Z-15:05:37Z):
  * athena: HTTP 200 (state=ok, used=5.25, limit=8.0, free=2.75, room=2, queued=2, age_seconds=10.81, warnings=[]) matches sase agent load -j (occupied_capacity=5.25, effective_limit=8.0, configured_limit=8, waiters=2); audit.jsonl 200 -> 200 (delta 0)
  * apollo: HTTP 200 (state=ok, used=4.0, limit=5.0, free=1.0, room=1, queued=0, age_seconds=4.53, warnings=[]) matches sase agent load -j (occupied_capacity=4.0, effective_limit=5.0, configured_limit=10, active TUI override=5, waiters=0); audit.jsonl 282 -> 282 (delta 0)
  * mac (kellys_mbp): HTTP 200 (state=ok, used=0.0, limit=2.0, free=2.0, room=2, queued=0, age_seconds=7.08, warnings=[]) matches sase agent load -j (occupied_capacity=0.0, effective_limit=2.0, configured_limit=2, waiters=0); audit.jsonl 204 -> 204 (delta 0)

[2026-12-29T15:07:27Z · bob-cli-19n.1.6--3] Completed rollout Steps 1-6 across apollo, athena, and mac: chezmoi capacity_logins rolled out (0bad1e9c), gateways and schedulers running sase 0.19.0+1061.g6806c5d59 / sase-core-rs 0.47.4+18.ge83db1f5a, /api/v1/capacity matches sase agent load -j with 0 audit lines added, and 1-hour scheduler RSS growth is within budget on all three hosts (+17.2 MiB apollo, +4.6 MiB athena, +10.7 MiB mac).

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

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19n.1.6--1][1] | Verify phase scope, decisions, and prior verification notes before continuing Steps 4-6 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.1.6.md

<!-- sase:referenced-by:end -->
