# Bead: bob-cli-1r — Give the MacBook vault-sync trigger an fswatch watcher instead of a bare 15s StartInterval

[Bead Pages](../README.md) / bob-cli-1r

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1n.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1n.land/README.md) · **Size:** medium
**Created:** 2026-08-27 17:35:36 EDT · **Closed:** 2026-09-06 15:17:36 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-1s][1] | Shipping an fswatch watcher to the MacBook means changing chezmoi-managed files on that machine, which bob-cli-1s says cannot take a plain `chezmoi apply` today. Expect to need the targeted --include workaround, or fix bob-cli-1s first. |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1s/README.md

<!-- sase:links:end -->

## Description

Epic bob-cli-1n's decision D9 gave athena and the MacBook different vault-sync triggers on purpose:

- athena runs a systemd user service executing `~/bin/bob_vault_sync_watch`, a loop around `inotifywait -t 15`. One blocking wait returns on either a file event or the timeout, so athena gets edge-triggered push plus a 15-second poll floor from a single process.
- The MacBook runs the LaunchAgent `~/Library/LaunchAgents/com.bbugyi.bob-vault-sync.plist` with `StartInterval 15` and **no watcher**, so every outbound change waits up to 15 seconds and each interval spawns a full `bob vault-sync -q` process.

D9 chose `StartInterval` over the research report's `fswatch`-under-`KeepAlive` recommendation because it needs no Homebrew dependency, has no resident process to leak, and launchd already handles sleep/wake and missed intervals natively. D9 closes with: "If a 15-second outbound delay from the MacBook ever becomes annoying, adding `fswatch` is a follow-up, not a redesign."

Related measurement: epic phase bob-cli-1n.6 recorded acceptance test #18 (idle CPU over 10 minutes) at a MacBook average of 1.875% against a stated ceiling of ~1.5% of one core, with 25 of 300 samples nonzero and a 142.7% peak. That profile is consistent with unconditional 15-second process spawns rather than a resident watcher, so an event-driven trigger may cut idle CPU as well as latency. Whoever takes this should coordinate with the remaining bob-cli-1n acceptance work on #18 rather than measuring twice.

Proposed by epic bob-cli-1n (decision D9), filed by bob-cli-1n.land.

---

\## Feature proposal

Replace or augment the MacBook's StartInterval-15 LaunchAgent with an event-driven fswatch watcher so vault edits made on the MacBook push immediately instead of waiting up to 15 seconds, and so idle CPU is not spent spawning bob vault-sync on an unconditional timer. Keep a timer floor as a backstop so a missed or dropped event cannot strand the vault, keep launchd's native sleep/wake handling, and ship the change through chezmoi like the rest of the MacBook trigger. Re-measure idle CPU afterward with total CPU-seconds over wall-clock, not sampled ps pcpu, and confirm acceptance test #18's ceiling is met.

Decision D9 in epic bob-cli-1n deliberately shipped the simpler StartInterval trigger first: it needs no Homebrew dependency, has no resident process to leak, and let the epic cut over without adding a new runtime dependency on the MacBook. D9 states outright that adding fswatch later is a follow-up rather than a redesign, because the sync policy lives in the Rust command and only the trigger differs per platform.

## Notes

[2026-08-27T21:38:36Z · bob-cli-1n.land] MEASUREMENT CORRECTION from bob-cli-1n.land. The description above suggests bob-cli-1n.6's sampled ps pcpu figures were the wrong methodology. That was too strong: summing pcpu snapshots at a uniform interval and dividing by the sample count is a valid Riemann approximation of CPU-seconds over wall-clock, and it cross-validates well. I independently measured athena's bob-vault-sync.service today with systemd cgroup accounting (CPUUsageNSec 12.97 CPU-seconds over 2431 wall-seconds of live operation) and got 0.533% of one core, against the 0.588% the phase agent obtained by sampling. The sampled numbers are trustworthy; their real weakness on the MacBook is small-sample error, because only 25 of 300 samples caught a running process, so the reported 1.875% carries meaningful uncertainty. Treat the Mac figure as a genuine modest overshoot of the ~1.5% target rather than a measurement artifact, and note it is already well under ob-sync-bob.service's measured 4% baseline. Prefer launchd/cgroup-style total-CPU-time accounting over a longer window when you re-measure, for precision rather than correctness.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1r: Give the MacBook vault-sync trigger an fswatch watcher instead of a bare 15s StartInterval [closed]"]
```
