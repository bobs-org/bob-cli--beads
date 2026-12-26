# Bead: bob-cli-18b — Review footer says "confirmed 74 days ago" for a task confirmed 4 days ago, across a month end

[Bead Pages](../README.md) / bob-cli-18b

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16k.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.land/README.md) · **Size:** small
**Created:** 2026-12-26 17:47:23 EST

## Description

Proposed by bob-cli-16k.1.5 (note #1) and reproduced by the bob-cli-16k.1 land agent at bob-plugins 6f56d96a. Older than that epic.

**Root cause.** `freshnessReviewLaneConfirmedDetail` (`plugins/bob-ledger-tools/src/120-freshness-footer.js`) subtracts two `freshnessDayNumberForDateText` values. That helper returns `planDayNumber`, which is `YYYYMMDD` as an integer and not a count of days. The difference is right only when both dates are in the same month.

**Fix.** Subtract real calendar days, and correct the helper's comment, which calls the value a "local day number". Check the other callers of `freshnessDayNumberForDateText`: comparing two `planDayNumber` values is fine, subtracting them is not. Add a footer test that crosses a month end and a year end.

---

\## Bug

- **Location:** `plugins/bob-ledger-tools/src/120-freshness-footer.js, freshnessReviewLaneConfirmedDetail`

Call freshnessReviewEntryView with a pending entry whose fresh is 2026-11-28 and { todayText: "2026-12-02" }. It says "confirmed 74 days ago"; the right answer is 4. 2026-10-28 on 2026-12-24 says 196 instead of 57. Two dates in one month are right.

The `]s` footer shows a wrong age on WIP and NEXT rows confirmed in an earlier month.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-18b: Review footer says \"confirmed 74 days ago\" for a task confirmed 4 days ago, across a month end [open]"]
```
