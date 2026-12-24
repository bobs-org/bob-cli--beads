# Bead: bob-cli-16e — Never offer to step a REVIEW task down on the decay card

[Bead Pages](../README.md) / bob-cli-16e

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-15t.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.land/README.md) · **Size:** large
**Created:** 2026-12-24 17:04:01 EST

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

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-16e: Never offer to step a REVIEW task down on the decay card [open]"]
```
