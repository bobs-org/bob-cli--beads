# Bead: bob-cli-us.4 — Research report with figures

[Bead Pages](../README.md) / [bob-cli-us](README.md) / bob-cli-us.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kb](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kb.md) · **Assignee:** `bob-cli-us.4` · **Size:** medium
**Created:** 2026-12-06 06:49:49 EST · **Closed:** 2026-12-06 13:26:35 EST
**Plan:** [202612/ship\_bob\_cli\_release\_train.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ship_bob_cli_release_train.md)

## Description

report: collect the train and CI run data, render charts and Mermaid diagrams, and publish the report and infographic in the research sidecar.

## Notes

[2026-12-06T18:25:56Z · bob-cli-us.4] PROPOSED FOLLOW-UP: Dispatch the release train from a host cron at a quiet hour instead of relying on GitHub schedule — GitHub created all 61 scheduled release.yml runs Nov 5–Dec 6 a median >=8.2 h (max >=19 h) after their 08:17/10:47 UTC slots, so 55/61 started 15:00–22:59 UTC, master's busiest landing hours (2.4 pushes/day at 17 UTC vs 0.6–0.7 at the slots). With merge-back a raced push no longer drops the release, but busy-hour runs still meet more raced commits and so more chances of a Cargo.toml/Cargo.lock/CHANGELOG.md merge conflict; at the train's real start times master stayed quiet for a 60-min gate only 16% of the time vs 34% at a random moment. Evidence: research:202612/bob_cli_release_train_recovery/bob_cli_release_train_recovery.md (Figures 4 and 5, data/derived/schedule_delay.csv, race_odds.csv).

[2026-12-06T18:26:35Z · bob-cli-us.4] Report published in the research sidecar at 202612/bob_cli_release_train_recovery/ (report .md, .diagrams.md, infographic PNG, figures/ with 7 figures as SVG+PNG, data/ with raw gh exports, derived tables, stats.json, and collect/derive/charts/render scripts). Data: 64 release.yml runs and 1,071 master push CI runs (Nov 5 - Dec 6, cutoff 18:00Z) plus 930 parsed failed-job logs. Verified: every PNG opened and checked against its caption; dataviz palette validator passes all-pairs for the 4-hue ledger palette (letters as secondary encoding); Mermaid figures rendered with mmdc 12.0.0 at fit 100%/100%/98%; every quoted number traces to data/derived/stats.json or a phase bead note; committer-time vs push-time race curves agree within 0.002; no emails or personal paths in committed files. Report linked: research:202612/bob_cli_release_train_recovery/bob_cli_release_train_recovery.md related plan:202612/ship_bob_cli_release_train.md. Corrects the plan's '0 green push runs since v0.6.0' snapshot (9 green on Nov 22-24; zero holds Nov 25 - Dec 5). One PROPOSED FOLLOW-UP added (host-cron dispatch, schedule delay). No epic-symbol entries.

## Dependencies

- **Depends on:** [bob-cli-us.3](bob-cli-us.3.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-us.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.4/README.md) | [bob-cli-us.4](bob-cli-us.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli--research | [`bob-cli--research@8e96132`](https://github.com/bobs-org/bob-cli--research/commit/8e96132d2f31a8d4f78f4751b92f9a81ca35081b) | docs(research): add bob-cli release train recovery report | [bob-cli-us.4](bob-cli-us.4.md) | 2026-12-06 13:28:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-us.4][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-us.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.land/README.md

<!-- sase:referenced-by:end -->
