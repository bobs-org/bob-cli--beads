# Bead: bob-cli-18h — Make Review, In Progress and Next the only lane sections and drop plan.split\_lane\_sections

[Bead Pages](../README.md) / bob-cli-18h

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16k.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.land/README.md) · **Size:** medium
**Created:** 2026-12-26 17:48:34 EST

## Description

Asked for by the landing section of `plan:202612/better_review_lane.md` (epic bob-cli-16k.1).

`plan.split_lane_sections: true` went live on athena, apollo and the Mac on 2026-12-26 (chezmoi 83c0d53d, vault commit 73cc39e1a). The switch exists so every writer could learn both layouts before any note changed.

**Before starting, check for trouble since then.** Look for repeated regrouping in `bob task reconcile --dry-run -f json`, grouping warnings, nested lane headings, sync conflicts or task losses in converted notes, and any use of `false` as a rollback. If there was trouble, fix that first.

**Then.**
- Write Review, In Progress and Next everywhere, in bob-cli and in Ledger Tools, with no setting.
- Retire `plan.split_lane_sections`: remove it from chezmoi, and decide whether an old config that still has it is ignored or warned about.
- Keep reading the old single heading and the four-chip row, so an old note, a restored version or a sync from an older checkout still converts.
- Update the shared vectors in both repos, and the configuration, status grouping and vault format docs.

The record `decisions:lane-sections-follow-the-lanes` describes the three states of the switch. Changing that needs a new record and Bryan's approval in the plan.

---

\## Feature proposal

The three lane sections become the only layout Bob writes, and the plan.split_lane_sections switch goes away.

The plan wants two weeks of live use first, and the epic closes the day the switch went on.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-18h: Make Review, In Progress and Next the only lane sections and drop plan.split_lane_sections [open]"]
```
