# Bead: bob-cli-bt — Add the Day Strip glossary term (alias: day stats)

[Bead Pages](../README.md) / bob-cli-bt

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-bp.land` · **Size:** small
**Created:** 2026-10-24 19:02:47 EDT · **Closed:** 2026-10-25 12:12:59 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-bs][1] | Glossary half of the same skipped Day strip memory follow-ups |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-bs/README.md

<!-- sase:links:end -->

## Description

\## Memory update

- **Path:** `glossary/day-strip.md`

Proposed by bob-cli-bp.2 note #2, bob-cli-bp.3 note #1, bob-cli-bp.4 note #2, bob-cli-bp.5 note #2, and bob-cli-bp.6 note #2 (epic bob-cli-bp, plan plan:202610/daily_note_day_strip.md). Add a glossary strand `glossary:day-strip` (alias: day stats) with `/sase_memory_write`: the read-only daily-stats receipt that bob-ledger-tools renders after the last line of every canonical daily note (`YYYY/YYYYMMDD.md`) in Live Preview, or wherever a `bob-day-stats` fence embeds it. It shows that note's own day only (Worked, Reviewed, Done, Created, Review closed tiles with eight history marks, plus the area time mix), reads every value from `bob stats`, and is never written into the note. Distinguish it from the Morning GTD Review Footer (the status-bar review item): "footer" names that, so this is the Day strip in code and docs and "Day stats" in UI copy and the `Toggle Day stats` command. Link [[morning-gtd-review-footer]] and [[pomodoro]], and the Day strip decision record (bob-cli-bs) once it lands. Source: bob-cli docs/stats.md#day-strip (41afa14b).

The epic selected glossary_term=no automatically (planner default, no human review), not by human rejection; no memory was changed during the epic or its landing. Run sase memory init only when implementing with appropriate authorization.

## Notes

[2026-10-25T12:42:24Z · bob-cli-bz.3] Superseded by epic bob-cli-bz (plan:202610/day_strip_under_the_badges.md): the proposed claims that the Day strip renders "after the last line" of every canonical daily note with eight history marks are superseded. The strip now renders under the plan badges in the rendered bob-plan block (Live Preview and Reading view) as two lines (LABEL-value facts; time mix plus so far · HH:MM), with no history marks, no collapse chevron, and no fence stand-down. The term should describe the under-the-badges placement. Do not edit memory.

[2026-10-25T16:12:59Z · bob-cli-c5.5] day-strip strand landed as sase/memory/glossary/day-strip.md (commit c2ef18c6); supersedes the under-the-badges rewrite — strip now sits above the badges with a root-parent bar

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-bt: Add the Day Strip glossary term (alias: day stats) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.59.gem][1] | Check open memory beads for day strip and related concepts | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.59.gem/README.md

<!-- sase:referenced-by:end -->
