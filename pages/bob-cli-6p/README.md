# Bead: bob-cli-6p — Show a POST-closeout review summary toast from that day's bob stats

[Bead Pages](../README.md) / bob-cli-6p

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-6l.land` · **Size:** medium
**Created:** 2026-10-11 17:31:03 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-6q][1] | The revisit may decide whether the closeout toast is worth keeping |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-6q/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-6l.6 (note #2); suggested in plan:202610/daily_stats.md rollout phase.

When the #gtd #post Morning review checklist row is completed during the ]s walk (bob-navigation-hotkeys 535-plugin-review-checklist-walk.js completeReviewChecklistRow), show one summary toast such as "Review closed · 41 answered · 1h 40m · keep 82%" built from that day's `bob stats` report via bob-ledger-tools api.stats.fetch (v2) — reviewed, review_time, and keep_rate for today. It must never block or fail the checklist answer; when bob or the report is unavailable it shows nothing. Values and display strings come from bob (no JS mirror of metric semantics).

---

\## Feature proposal

When the #gtd #post Morning review row completes in the ]s walk, show one toast like 'Review closed · 41 answered · 1h 40m · keep 82%' from today's bob stats report.

The Daily Stats plan's rollout phase recorded this as a follow-up; v1 keeps Stats a weekly instrument with no daily-surface additions.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-6p: Show a POST-closeout review summary toast from that day's bob stats [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
