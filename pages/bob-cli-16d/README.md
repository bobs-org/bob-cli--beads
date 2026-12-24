# Bead: bob-cli-16d — Give returned tasks their own REVIEW group in the \]s morning walk

[Bead Pages](../README.md) / bob-cli-16d

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-15t.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.land/README.md) · **Size:** large
**Created:** 2026-12-24 17:03:35 EST

## Description

Proposed by bob-cli-15t.1.5 (note #2) and filed by the bob-cli-15t.1 land agent. Bryan chose it in the epic's plan review: `morning_walk = both` in plan:202612/needs_review_lane_1.md.

Today a returned `[/]` task still walks in the PENDING group of `]s`, so the morning walk mixes work that is moving with work that waits on Bryan.

Scope:
- Add a REVIEW group right after PENDING in the `]s` tier order, in both engines: `bob freshness` and `bob walks` (`s`) in bob-cli, and the freshness queue, footer, selector, and notices in bob-ledger-tools and bob-navigation-hotkeys.
- Use the one lane rule. Never copy it: `plan_budget::review::is_in_review` in bob-cli and `reviewLaneGroup` (behind `api.isInReview`) in bob-ledger-tools.
- The group only regroups rows that are already due, as GMAIL did (bob-cli-13d.1 is the closest precedent). Stamps, intervals, and the walk total stay the same.
- Pin both engines with shared vectors.
- Bob Mac Capture shows the tier name from `bob walks`; check that it accepts a new one.

Decisions it changes: the tier list in decisions:review-attention-follows-the-walk and decisions:recurring-occurrences-walk-when-due. It rests on decisions:review-is-read-from-the-agent. Those memory edits need Bryan's approval in the plan.

---

\## Feature proposal

A REVIEW group right after PENDING in the ]s walk, holding the due [/] tasks whose agent waits on Bryan, in bob-cli and the plugins.

The REVIEW lane epic (bob-cli-15t.1) kept ]s unchanged by design and records this as a follow-up.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-16d: Give returned tasks their own REVIEW group in the ]s morning walk [open]"]
```
