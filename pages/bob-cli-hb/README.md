# Bead: bob-cli-hb — Record decisions:off-clock-links-are-uncapped after reviewer declined it for 202611/off\_clock\_links\_uncapped

[Bead Pages](../README.md) / bob-cli-hb

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.18j--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.18j.md) · **Size:** small
**Created:** 2026-11-05 09:24:12 EST · **Closed:** 2026-11-27 10:08:51 EST

## Description

\## Memory update

- **Path:** `decisions/off-clock-links-are-uncapped.md`

Add decisions strand decisions:off-clock-links-are-uncapped, modeled on decisions:off-clock-follows-tag-then-note-default. Applies to: the bob-cli plan budget, bob-ledger-tools, and Bob Mac Capture (through plan_budget). Claim: a Task Link whose task resolves off-clock never counts toward plan.max_links; it stays a Today task; unresolved links stay counted. Why: the user asked for it: off-clock life should not use up the daily focus budget. Rejected alternatives: dropping off-clock tasks from Today (it pushes them into NEXT/PENDING sections and removes the marks); exempting by session name the way PLAN is exempted (the clock is per task, not per session); a separate off-clock cap (not requested). Cost: the budget now needs vault resolution in both engines; uncached targets briefly count in Obsidian. Reopens when: off-clock work needs a cap of its own. Evidence: plan 202611/off_clock_links_uncapped.md; link [[decisions:off-clock-follows-tag-then-note-default]].

## Notes

[2026-11-27T15:08:51Z · 1h4] Triage 2026-11-27: the source plan's reviewer decisions (final, reviewer via ACE) set decision_record = no, as the bead title notes. Per the sase_memory_write rule, a human-declined memory decision files nothing, so this record is not wanted.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-hb: Record decisions:off-clock-links-are-uncapped after reviewer declined it for 202611/off_clock_links_uncapped [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:18j--code][1] | Need the candidate report | 1 |
| read-by | [agent:bob-cli-hj.land][2] | Mirror the precedent for a declined decision-record follow-up task | 1 |
| read-by | [agent:bob-cli-hn.land][3] | Use as precedent for a memory task filed after a reviewer-declined record | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.18j.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hj.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hn.land.md

<!-- sase:referenced-by:end -->
