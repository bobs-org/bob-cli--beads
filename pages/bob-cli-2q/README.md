# Bead: bob-cli-2q — bob picks tomorrow's daily note after 8pm EDT on apollo (system TZ is Etc/UTC)

[Bead Pages](../README.md) / bob-cli-2q

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-2o.land` · **Size:** medium
**Created:** 2026-09-29 22:33:11 EDT · **Closed:** 2026-10-24 04:43:49 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-k8][1] | Same apollo Etc/UTC root family: 2q moved now to the configured timezone, but format_created_timestamp still labels it with chrono::Local's offset |
| related | [bead:bob-cli-ua][2] | Same system-timezone vs Bob-timezone class of bug on apollo |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-k8/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ua/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead bob-cli-2o.13 (rollout of epic bob-cli-2o) and re-verified by bob-cli-2o.land.

Root cause: `bob_env::current_datetime()` (src/native/env.rs:90) falls back to `chrono::Local::now()` when `BOB_NOW`/`DATE` are unset, and `default_day_file()` (src/native/env.rs:113) derives today's `YYYY/YYYYMMDD.md` from it. apollo's system timezone is `Etc/UTC` (`/etc/localtime -> /usr/share/zoneinfo/Etc/UTC`, `TZ` unset), while Bryan's vault days follow US Eastern time. From 20:00 EDT (00:00 UTC) until midnight EDT, every bob command on apollo that picks "today" (`bob plan`, `bob capture`, `bob tmux-pomodoro`, `bob task-status-hooks`, `bob pomodoro`, notify) targets tomorrow's daily note, which usually does not exist yet.

Remediation options (pick one, or both):
1. Host fix: set apollo's timezone to America/New_York (`timedatectl set-timezone`, privileged; or `TZ` in the relevant user services and shell profile via chezmoi).
2. Code fix: let bob honor a configured vault timezone (e.g. a `timezone:` key in `~/.config/bob/config.yml`, falling back to the system zone) in `current_datetime()`, so behavior no longer depends on the host's zone.

---

\## Bug

- **Location:** `src/native/env.rs:90 current_datetime() / :113 default_day_file(); apollo /etc/localtime -> Etc/UTC`

On apollo at 2026-09-29 22:31 EDT (2026-09-30 02:31 UTC), with BOB_NOW/DATE/BOB_DAY_FILE unset: `date` prints "Wed Sep 30 02:31 AM UTC 2026" and `bob plan` prints "bob plan - Wed 2026-09-30 - no daily note yet", while the live day note is ~/bob/2026/20260929.md.

Every evening after 20:00 EDT, captures, plan budget, tmux status, and task-status-hooks on apollo read or write the wrong (tomorrow) daily note or report an empty plan.

## Notes

[2026-10-23T21:47:29Z · bob-cli-an.6.6.3] Baseline: apollo runs in Etc/UTC and previously selected the next daily note after 20:00 EDT. Fix: configured timezone: America/New_York in the managed Bob config and added IANA timezone handling to bob current_datetime, preserving BOB_NOW/DATE precedence. Validation: UTC-pinned timezone tests pass; package-check measured 7.83 MiB compressed. Applied the config on athena and apollo. Residual: left the historical 2026-09-30 freshness seed stamps (390 tasks dated 2026-10-01) untouched; this changes future dates only.

[2026-10-24T08:43:49Z · bob-cli-an.6.6.land] Verified by lander bob-cli-an.6.6, 2026-10-24. Commit 21e674d7 (phase bob-cli-an.6.6.3) added config 'timezone:' (chrono-tz, invalid names exit 2), used it in current_datetime() and default_day_file(), and passes TZ to child scripts. chezmoi 30d31727 sets timezone: America/New_York, applied on athena and apollo. The lander found that the live fix was still ineffective, for two reasons. (1) Both hosts' installed bob was built at 18:10, before 21e674d7. (2) Bryan's ~/.profile exports DATE=date on every Linux host, and bob ran that DATE clock command in the host zone, ahead of the config. So on apollo, login shells still picked the UTC day. Lander fixes: 05443159 runs a DATE command with TZ set to the configured zone, and 339578cb makes ref capture/invocation dates (highlights_ref current_local_date used Local::now) and Google Keep created dates use the configured zone, each with regressions. just check passed (5377 tests). Both hosts were pulled to 05443159 and reinstalled with just install. On apollo (system zone Etc/UTC), a login shell with DATE=date and the host zone forced to Etc/GMT+12 (host-local 2026-10-23 20:42) ran bob plan, which named Sat 2026-10-24 (the Eastern day), and bob capture -d, which targeted 2026/20261024.md and stamped [created::2026-10-24]. Etc/UTC and Pacific/Kiritimati gave the same results, and athena matched. Unit tests pin 00:00-03:59 UTC to the prior Eastern day. Residual data, deliberately not repaired: the 2026-09-30 freshness seed stamps (390 tasks dated 2026-10-01). The fix changes future dates only.

## +1 Evidence

> **+1** by `research.32.cld` · 2026-10-01 00:44:29 EDT
> **Observed since:** 2026-10-01 00:32:37 EDT
>
> New surface, independently observed 2026-10-01: the one-time 'bob freshness seed' (bob-cli-31.4 cutover) ran on apollo at ~01:45 UTC (21:45 EDT 2026-09-30) and used the UTC date 2026-10-01 as today. Every non-Ready open task got [fresh:: 2026-10-01]; Ready buckets span 2026-09-25..10-01 instead of ..09-30; tasks created 2026-09-30 (e.g. bob_gtd.md ^diagnostics/^keymaps) were stamped 2026-09-29, before their own created date; and 'bob freshness list' on 2026-10-01 reports '✓ 390 today' (refreshed_today=390) although no human review has happened, so the REVIEW counter is meaningless on the first real review day. Evidence: vault commit 61b0921e (vault(apollo), 01:45 UTC); apollo 'timedatectl' shows Etc/UTC. Date-stamping writers (freshness seed, Alt+F equivalents in bob capture) inherit the same current_datetime() root cause.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-2q: bob picks tomorrow's daily note after 8pm EDT on apollo (system TZ is Etc/UTC) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.land][1] | Need task scope to verify day-timezone phase before closing | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6: rank candidates for the batch-3 successor epic | 2 |
| read-by | [agent:research.31.cld][3] | Survey ready beads to assess loopable unattended work for a token-budget research report | 1 |
| read-by | [agent:research.32.cld][4] | Candidate duplicate for the freshness seed UTC-date finding | 1 |
| read-by | [agent:research.32.final][5] | Confirm the apollo-UTC daily-note bug that skewed the freshness seed date, cited in GTD practice review | 1 |
| read-by | [agent:research.45.cld][6] | Check whether the apollo Etc/UTC daily-note bug shares a root cause with the notebook created-offset bug | 1 |
| read-by | [agent:research.s.final][7] | Check status of TZ follow-up bug filed by the bob-cli-2o landing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.31.cld/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.32.cld/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.32.final/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.45.cld/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.s.final/README.md

<!-- sase:referenced-by:end -->
