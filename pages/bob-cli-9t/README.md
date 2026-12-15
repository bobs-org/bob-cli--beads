# Bead: bob-cli-9t — Record the Today mark decision (decisions:today-mark-shows-ledger-today)

[Bead Pages](../README.md) / bob-cli-9t

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-9r.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-9r.land.md) · **Size:** small
**Created:** 2026-10-19 11:32:45 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-9r][1] | Epic whose phases proposed this decision record |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-9r/README.md

<!-- sase:links:end -->

## Description

\## Memory update

- **Path:** `decisions/today-mark-shows-ledger-today.md`

Proposed by bob-cli-9r.1 note 1, 9r.2 note 1, 9r.3 note 1, 9r.4 note 1, and 9r.5 note 1. Add the immutable decision strand `decisions/today-mark-shows-ledger-today.md` (keyword "Today Marks Show The Ledger Today As A Display-Only 🍅"), shaped like the existing decisions strands. Claim: open #task lines on today's plan (a dedicated Task Link under one of today's open Pomodoros) show a display-only 🍅 right after the identity glyph, computed at read time from the bob-ledger-tools Today cache; truthful or neutral (duplicate ids, unprovable rendered rows, cache-not-ready, and daily notes stay unmarked); never written to the vault. Rejected alternatives: residence in the daily note, history (closed-Pomodoro links), a TODAY pill, a sun mask, a trailing chip, a line tint, and an opt-in body-class gate (it would hide marks in popouts; see bob-cli-9q). Cost: a second read-time consumer of the JS Today cache. Reopens when Bryan finds the mark noisy or wants the history ghost tone. Evidence: plan:202610/today_marks.md, research:202610/today_task_line_marks/today_task_line_marks.md, bob-cli docs/today-marks.md (1b158e66), bob-plugins ee9d7e6/66a9597/e4c71bc/035296a. Link [[decisions/today-is-read-from-the-ledger]]. Run sase memory init only when implementing with appropriate authorization. The epic selected memory_today_mark_record=no automatically (planner default, no human review), not by human rejection; no memory was changed during the epic or its landing.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-9t: Record the Today mark decision (decisions:today-mark-shows-ledger-today) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-bp.land][2] | Mirror the format of a prior skipped-decision-record memory task | 1 |
| read-by | [agent:research.3b.cld][3] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-bp.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
