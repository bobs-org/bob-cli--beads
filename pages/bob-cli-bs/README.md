# Bead: bob-cli-bs — Record the Day strip decision (decisions:day-strip-shows-the-days-facts)

[Bead Pages](../README.md) / bob-cli-bs

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-bp.land` · **Size:** small
**Created:** 2026-10-24 19:02:36 EDT · **Closed:** 2026-11-27 10:08:58 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-bt][1] | Glossary half of the same skipped Day strip memory follow-ups |
| related | [bead:bob-cli-cp][2] | Future keep/remove/recap result affects the pending Day strip decision scope; human-declined decision_record remains separate |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-bt/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-cp/README.md

<!-- sase:links:end -->

## Description

\## Memory update

- **Path:** `decisions/day-strip-shows-the-days-facts.md`

Proposed by bob-cli-bp.2 note #1, bob-cli-bp.3 note #1, bob-cli-bp.4 note #1, bob-cli-bp.5 note #1, and bob-cli-bp.6 note #1 (epic bob-cli-bp, plan plan:202610/daily_note_day_strip.md). Add the immutable decision strand `decisions/day-strip-shows-the-days-facts.md` (keyword "The Day Strip Shows The Day's Facts, Never Targets"), shaped like the existing decisions strands, with `/sase_memory_write`.

- Applies to: bob-ledger-tools and bob-cli.
- Claim: the Day strip shows the note's own day as facts, never targets (no deltas, percentages, goals, streaks, or status colours); it renders virtually after a canonical daily note's last line in Live Preview and is never written to the file; bob owns every number; it spawns `bob stats` only when it is on screen, the data has changed, and it has aged.
- Why: the research's placement and data evidence (a template fence would reach 26 of 1,169 daily notes; a virtual mount reaches all), and it refines the prior Stats research's R9 ("daily is where they become targets").
- Rejected alternatives: a template-written fence, a status-bar or sidebar variant, numbers written into notes or vault caches, a Reading-view bottom mount (the fragile path; reading_view=no shipped).
- Cost: one CodeMirror StateField block-widget pattern, plus a refresh policy separate from the Stats page.
- Reopens when: Bryan finds himself working to move its numbers, wants a mobile surface, or needs it written into notes.
- Evidence: research:202610/daily_note_day_strip/daily_note_day_strip.md, bob-cli docs/stats.md#day-strip (41afa14b), bob-cli 0fc6ebfa, bob-plugins 6ce2e17/38b6b1b/5f1df8b/af1e691 and the 1.67.1 mount fix from the bob-cli-bp landing.

The epic selected decision_record=no automatically (planner default, no human review), not by human rejection; no memory was changed during the epic or its landing. The glossary half is a separate bead. Run sase memory init only when implementing with appropriate authorization.

## Notes

[2026-10-25T12:42:20Z · bob-cli-bz.3] Superseded by epic bob-cli-bz (plan:202610/day_strip_under_the_badges.md): the proposed claims that the Day strip renders "after the last line" as a CodeMirror StateField, shows eight history marks, and has a collapse chevron are superseded. The strip now renders under the badges in the rendered bob-plan block (Live Preview and Reading view) as two lines with no history marks, no collapse, and no fence stand-down. The record should describe the under-the-badges placement. Do not edit memory.

[2026-10-25T16:13:06Z · bob-cli-c5.5] Day strip now renders above the badges with a root-parent bar (root_parent dimension shipped in c5.2, strip in c5.3, dash in c5.4) and rollup is retired; the decision record itself stays Bryan's call. Do not edit memory for it.

[2026-10-26T18:40:52Z · bob-cli-cn.3] The Day strip now shows a neutral typical-day reference line under each numeric fact (median of the 7 days before D, at least 4 with data; see epic bob-cli-cn). Its "no deltas" wording needs Bryan's re-scope before anyone records the decisions strand, since the strip now carries a comparison by design.

[2026-11-17T16:11:17Z · 1dh] 2026-11-17 triage (candidate to cancel, Bryan's call): every key claim in the proposed record was overtaken (notes 1-3: it renders above the badges and shows a typical-day comparison line), glossary:day-strip documents current behaviour, and epic bob-cli-cn's reviewer chose decision_record = no for the replacement record.

[2026-11-27T15:08:58Z · 1h4] Triage 2026-11-27: this bead's notes #1-#3 say every drafted claim was overtaken (the strip moved above the badges and gained a typical-day line). The replacement record was declined by a human reviewer (bob-cli-cn DECISIONS: reviewer via ACE, decision_record = no). glossary:day-strip already exists (bob-cli-bt closed done).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-bs: Record the Day strip decision (decisions:day-strip-shows-the-days-facts) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3b.cld][1] | Ranking open task beads; list JSON omitted these descriptions | 1 |
| read-by | [agent:research.59.gem][2] | Check open memory beads for day strip and related concepts | 1 |
| read-by | [agent:research.5d.final][3] | Need the description text of the pending Day strip decision to see what a comparison would reverse | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.59.gem/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.5d.final/README.md

<!-- sase:referenced-by:end -->
