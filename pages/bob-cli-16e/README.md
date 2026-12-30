# Bead: bob-cli-16e — Never offer to step a REVIEW task down on the decay card

[Bead Pages](../README.md) / bob-cli-16e

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-15t.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.land/README.md) · **Size:** large
**Created:** 2026-12-24 17:04:01 EST · **Closed:** 2026-12-29 21:16:19 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-16d][1] | Both change how the morning walk treats returned tasks, and touch the same freshness code |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-16d/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-15t.1.5 (note #3) and filed by the bob-cli-15t.1 land agent. Bryan chose it in the epic's plan review: `morning_walk = both` in plan:202612/needs_review_lane_1.md.

A returned `[/]` task still ages like other WIP. After `freshness.decay.pending_keeps` due keeps, the next one opens the decay card and offers to step the task down to Next, although the task is waiting on Bryan's answer to an agent and not on more work.

Scope:
- The decay card skips a `[/]` task that is in REVIEW, so a due keep on it stamps as usual and does not open the card.
- Decide what the skipped keep does to the count: whether it is logged, and whether the count restarts once the task leaves REVIEW.
- bob-cli (`decide` in `bob freshness`), bob-ledger-tools, and bob-navigation-hotkeys must agree, pinned by shared vectors.
- Use the one lane rule: `plan_budget::review::is_in_review` and `api.isInReview`. Never copy it.

It narrows decisions:task-decay-is-one-ladder and rests on decisions:review-is-read-from-the-agent. The memory edit needs Bryan's approval in the plan.

---

\## Feature proposal

The decay card skips [/] tasks whose agent waits on Bryan, so a due keep on a returned task never offers to step it down.

The REVIEW lane epic (bob-cli-15t.1) kept freshness and decay unchanged by design and records this as a follow-up.

## Notes

[2026-12-26T22:55:12Z · bob-cli-16k.1.land] From the bob-cli-16k.1 land agent: due REVIEW rows now walk in their own group (tier in_review) in both engines, and they carry base_tier: pending (baseTier in Ledger Tools). Keeps, decay and the decay card still follow base_tier, so this task is unchanged and still open. The decay skip can test the in_review tier or the row's agent instead of asking the lane rule again. See decisions:review-walks-in-its-own-group.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-16e: Never offer to step a REVIEW task down on the decay card [closed]"]
```

## Runs

- [bob-cli-1al](../bob-cli-1al/README.md) ✓ done · 2026-12-29

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16k.1.land][1] | Plan's landing step names this bead | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.land/README.md

<!-- sase:referenced-by:end -->
