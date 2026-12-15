# Bead: bob-cli-6q — Four-week Daily Stats revisit: keep metrics that changed a decision, hide the rest

[Bead Pages](../README.md) / bob-cli-6q

**Status:** ◈ snoozed · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-6l.land` · **Size:** small
**Created:** 2026-10-11 17:31:08 EDT

## Snooze

> **Until:** 2026-10-26 06:47:58 EDT
> **Snoozed by:** `bryanbugyi34@gmail.com` · 2026-10-12 06:47:58 EDT
>
> Needs four weeks of review-journal data; the journal starts with the first ]s walk after 2026-10-11

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-6p][1] | The revisit may decide whether the closeout toast is worth keeping |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-6p/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-6l.6 (note #3); planned in plan:202610/daily_stats.md rollout phase.

After four weeks of review-journal data (the journal starts with the first ]s walk after the writer shipped, expected 2026-10-12), review the Daily Stats metrics with Bryan: keep the metrics that changed a decision during weekly prunes, hide the rest through `stats.hide` / `stats.overview` in ~/.config/bob/config.yml, and only then consider whether goals belong anywhere (goals and targets are explicitly out of scope for v1). Output: config changes and, if warranted, a decision record via /sase_memory_write.

---

\## Feature proposal

After four weeks of review-journal data, review the Stats metrics with Bryan, hide the ones that changed no decision, and only then consider goals.

It needs four weeks of real use and Bryan's judgment; the epic could only ship the instrument.

## Notes

[2026-10-11T21:32:03Z · bob-cli-6l.land] Snoozed until 2026-11-09T09:00:00-05:00 (in 29d). Reason: Needs four weeks of review-journal data; the journal starts with the first ]s walk after 2026-10-11

[2026-10-12T10:47:58Z · bryanbugyi34@gmail.com] Re-snoozed until 2026-10-26T06:47:58-04:00 (in 14d), replacing the wake time 2026-11-09T09:00:00-05:00. Reason: Needs four weeks of review-journal data; the journal starts with the first ]s walk after 2026-10-11

[2026-10-23T21:19:39Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): prerequisite NOT met. The bead wakes 2026-10-26, but four weeks of review-journal data are needed and ~/bob/.bob/stats/review/*.jsonl spans only 2026-10-12 to 2026-10-23. Four weeks lands around 2026-11-09.

[2026-11-17T16:11:37Z · 1dh] 2026-11-17 triage: snoozed, but the four weeks of journal data it waits for now exist (journal runs from 2026-10-12), so it can be done.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-6q: Four-week Daily Stats revisit: keep metrics that changed a decision, hide the rest [snoozed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
