# Bead: bob-cli-s9.3 — Mac dotfiles for sync cadence, Hammerspoon, and SSH multiplexing

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.3` · **Size:** small
**Created:** 2026-11-30 10:22:03 EST · **Closed:** 2026-11-30 11:21:29 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

mac-dotfiles: in chezmoi, set the vault-sync LaunchAgent cadence per the sync_interval decision with a reload script, slow the Hammerspoon ping to 10 s, run the Hammerspoon pomodoro bob calls without a login shell, and multiplex SSH for the vault's GitHub remote.

## Notes

[2026-11-30T16:21:14Z · bob-cli-s9.3] PROPOSED FOLLOW-UP: Quiet or scope github.com SSH multiplexing on athena — the shared github.conf Include multiplexes github.com on every tailnet host; on athena 16 parallel git ls-remotes all succeeded, but GitHub refused 6 extra sessions on the master ("mux_client_request_session: session request failed: Session open refused by peer") and OpenSSH fell back to direct connections with "ControlSocket ... already exists, disabling multiplexing" on stderr. Consider limiting the github.com multiplexing to the Mac (where the vault remote is github.com) or accepting the stderr noise.

[2026-11-30T16:21:29Z · bob-cli-s9.3] Verified the earlier chezmoi commit 74807555 (StartInterval 60 per sync_interval=s60, darwin reload run script keyed on the plist hash, ping INTERVAL_SECONDS 10, config/state reads cached by mtime, pomodoro/themes via hs.task on ~/.cargo/bin/bob with no login shell or DATE, github.conf Include first) and fixed four defects in it. (1) HANDOFF_SECONDS stayed 6 while the Hammerspoon heartbeat now refreshes every 10 s, so tmux_ping (status-interval 2) took the fallback path ~4 s of every tick and pinged every 10 s while the Mac was locked; raised to 15 in both tmux_ping and ping_window.lua, README updated, with 2 new bash regression tests that fail at 6. (2) The env allowlist was passed as a 4th hs.task.new argument, which Hammerspoon ignores; now applied through task:setEnvironment (newBobTask helper), and the spec mock rejects a 4th argument. (3) ControlPath ~/.ssh/cm-%C hashes only the resolved host/port/user, so github-bob (id_bob_vault) and github.com (id_sase_service) shared one master on athena; now cm-%n-%C, with a test that fails on the old value. Athena had this live for a few minutes after chezmoi update, so github.com pushes then could have used the vault key; I closed that master twice and applied the fixed github.conf to athena. (4) The reload hook could fail when bootstrap races a still-registered running job; it now waits for launchctl print to clear and retries bootstrap (new 7-test hook suite). The include hook moves a buried github.conf Include to line 1 instead of duplicating it. just check green: 684 bash, 601 Hammerspoon, nvim, python, lint. athena ssh -G: github-bob keeps HostName/port/id_bob_vault and gets controlmaster auto, controlpersist 600, and cm-github-bob-<hash>; live ls-remote OK. Mac (reachable, read-only, chezmoi not applied there): bob pomodoro/themes succeed under the exact minimal env, direct exec 0.02 s vs 0.23 s via zsh -lc; ssh -G preview gives github.com multiplexing with its own socket. The Mac vault remote is git@github.com:bobs-org/bob.git, not github-bob, so the github.com entry is what speeds Mac sync. Hammerspoon footprint 78 MB at 11:05 and 41 MB at 11:15 (PID 826, peak 115 MB): no growth. Overlay re-audit found no canvas leaks (keycast, screenshot_region, screen_recorder all delete before recreating). Bryan: run chezmoi update on the Mac to reload the LaunchAgent.

## Dependencies

- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.3/README.md) | [bob-cli-s9.3](bob-cli-s9.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@7480755`](https://github.com/bbugyi200/dotfiles/commit/748075559141730e6f6a64a317649bbad7ed225e) | feat(mac-sync): add reload support and SSH multiplexing | [bob-cli-s9.3](bob-cli-s9.3.md) | 2026-11-30 10:46:25 EST |
| chezmoi | [`chezmoi@2d83acd`](https://github.com/bbugyi200/dotfiles/commit/2d83acdd6cc292f2e2f7803136ac04b224e8b2b2) | fix(mac-sync): harden ping handoff, bob task env, and SSH multiplexing | [bob-cli-s9.3](bob-cli-s9.3.md) | 2026-11-30 11:22:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ib--code][1] | Check current phase states and required guard-note targets before implementing the approved plan | 1 |
| read-by | [agent:bob-cli-s9.3][2] | Need the phase scope and design file | 2 |
| read-by | [agent:gm][3] | Check phase decisions and scope for breaking-change review | 1 |
| read-by | [agent:gm.f0][4] | Follow-up risk review: check landed-phase notes and follow-ups for breakage risk | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ib.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm.f0/README.md

<!-- sase:referenced-by:end -->
