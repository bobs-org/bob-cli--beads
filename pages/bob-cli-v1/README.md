# Bead: bob-cli-v1 — Dispatch the release train from a host cron at a quiet hour instead of relying on GitHub's late schedule

[Bead Pages](../README.md) / bob-cli-v1

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-us.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.land/README.md) · **Size:** large
**Created:** 2026-12-06 13:36:46 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-us][1] | Proposed by bob-cli-us.4; the epic shipped the merge-back integration this task's conflict-odds argument builds on |
| related | [bead:bob-cli-xp][2] | Both concern whether the daily release train can ship |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-us/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-xp/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Dispatch bob-cli's release train (`.github/workflows/release.yml`) from a host cron at a quiet New York hour, for example on athena through the chezmoi cron data and `cronctl` (read the `crontab` reference memory and use the `/crontab` skill), running `gh workflow run release.yml -R bobs-org/bob-cli --ref master` with no inputs. Do not rely on GitHub's `schedule` trigger alone.

Evidence (bob-cli-us.4 note #1; research:202612/bob_cli_release_train_recovery/bob_cli_release_train_recovery.md, Figures 4 and 5, data/derived/schedule_delay.csv and race_odds.csv):
- GitHub created all 61 scheduled release.yml runs from Nov 5 to Dec 6 a median of at least 8.2 h (max at least 19 h) after their 08:17 and 10:47 UTC cron slots.
- 55 of those 61 runs started between 15:00 and 22:59 UTC, master's busiest landing hours: 2.4 pushes/day at 17 UTC vs 0.6-0.7 at the slots.
- At the train's real start times, master stayed quiet for a 60-minute gate only 16% of the time, vs 34% at a random moment.

Why it still matters after merge-back (decisions:release-bumps-merge-back): a raced push no longer drops the release, but busy-hour runs still meet more raced commits. Each one is another chance of a Cargo.toml, Cargo.lock, or CHANGELOG.md merge conflict, which fails the train closed and drops the day.

Safety: a `workflow_dispatch` with no inputs runs the same guard as the schedule (`tools/release/train_guard.py` `decide`). It enforces at most one release per New York day, so a host dispatch plus the GitHub schedule can never double-ship.

Open design questions for the worker:
- Keep GitHub's `schedule` as a fallback, or drop it?
- Which host, and how is `gh` authenticated there with the workflow scope?
- Does this need a new decision record refining decisions:bob-cli-releases-ride-a-daily-train? Memory edits need the owner's authorization; use `/sase_memory_write`.
- Update docs/develop/releases/reference.md (schedule table and the 2-19 h delay note) and how-the-release-train-works.md.


The bob-cli-us epic's scope was shipping v0.7.0 and removing the fast-forward push race with merge-back. Changing what triggers the train is a separate scheduling and infrastructure change: it spans the chezmoi cron data and may need a release-policy decision record. bob-cli-us.4 found the evidence for it only while writing the post-release report.

## References

- research:202612/bob\_cli\_release\_train\_recovery/bob\_cli\_release\_train\_recovery.md

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-v1: Dispatch the release train from a host cron at a quiet hour instead of relying on GitHub's late schedule [ready]"]
```
