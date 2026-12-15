# Bead: bob-cli-kv — Spike a read-only bank feed (SimpleFIN or Teller) if the trial shows the weekly QFX download is the friction

[Bead Pages](../README.md) / bob-cli-kv

**Status:** ◈ snoozed · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-kd.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kd.land/README.md) · **Size:** large
**Created:** 2026-11-12 10:28:32 EST

## Snooze

> **Until:** 2026-12-14 09:00:00 EST
> **Snoozed by:** `bob-cli-kd.land` · 2026-11-12 10:31:20 EST
>
> Gated on Bryan's 2-4 week bank trial (started 2026-11-12) and at least two months of bank rows; wake once December rows exist

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-kd][1] | Bank epic whose trial gates this follow-up; plan section lists it as a proposed follow-up |
| related | [bead:bob-cli-lf][2] | Trial outcome decides whether the snoozed bank-feed spike is still needed (kv_snooze = hold) |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-kd/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-lf/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-kd.7 (bank epic wrap-up, note #3); follow-up 3 in
`plan:202611/bank_daily_acknowledgment.md`.

Conditional: do this only if the 2–4 week bank trial shows that the weekly manual Wells
Fargo QFX download (the Monday `Bank import` PRE chore → `bob bank import
~/Downloads/*.qfx`) is the friction. If the trial shows the friction is typing or
categorizing instead, cancel this task (the plan's Trial section says to drop categories
from the chore in that case, not to add a feed).

Spike: evaluate a read-only feed (SimpleFIN Bridge or Teller) against Wells Fargo
checking: posted-only transactions, stable transaction IDs usable as the import identity
(`sha256(alias + "\n" + bank_id)`), ledger balance for the balance proof, credential
storage that keeps no bank credentials or account numbers in the vault, and cost. Output
a recommendation; any implementation would feed the existing `bob bank import`
planner/journal rather than a new write path. This would also reopen the "weekly manual
download" cost the bank epic accepted.

---

\## Feature proposal

Evaluate SimpleFIN Bridge or Teller as a read-only Wells Fargo feed for bob bank import, only if the trial shows the weekly QFX download is the friction.

The bank epic chose a weekly manual QFX import for v1; a feed is conditional on trial evidence that does not exist yet.

## Notes

[2026-11-12T15:31:20Z · bob-cli-kd.land] Snoozed until 2026-12-14T09:00:00-05:00 (in 1mo). Reason: Gated on Bryan's 2-4 week bank trial (started 2026-11-12) and at least two months of bank rows; wake once December rows exist

[2026-11-13T20:51:06Z · bob-cli-lc.land] kv_snooze = hold (epic bob-cli-lc, plan:202611/bank_weekly_category_walk.md): stays snoozed until 2026-12-14; the weekly Category-card walk trial decides then whether a bank feed is still needed (trial review follow-up filed from bob-cli-lc.8).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-kv: Spike a read-only bank feed (SimpleFIN or Teller) if the trial shows the weekly QFX download is the friction [snoozed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4i.cld][1] | Bank feed spike relates to QFX download toil the user raised | 1 |
| read-by | [agent:research.4i.grk][2] | Need the QFX-friction feed-spike follow-up that this request may reopen | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4i.cld/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4i.grk/README.md

<!-- sase:referenced-by:end -->
