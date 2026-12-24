# Bead: bob-cli-16f — Open a grouped list of waiting tasks from the REVIEW badge

[Bead Pages](../README.md) / bob-cli-16f

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-15t.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.land/README.md) · **Size:** large
**Created:** 2026-12-24 17:04:18 EST

## Description

Proposed by bob-cli-15t.1.5 (note #4) and filed by the bob-cli-15t.1 land agent. Bryan chose it in the epic's plan review: `badge_opens = custom_list` in plan:202612/needs_review_lane_1.md. The epic shipped the badge opening `dash#REVIEW Tasks`, as that plan says.

Clicking the REVIEW badge should open a list of the waiting tasks, grouped as the `a` walk groups them (needs you, failed, to review), each with its agent's result, so Bryan can pick one without scrolling the dashboard.

Scope:
- bob-ledger-tools: the daily and dashboard REVIEW badges (`renderDashboardLaneBadge` with `lane: "review"`).
- Group and order rows with the agent walk's own queue (`073-agent-walk-model.js`, `073a-review-lane-model.js`). Never copy the rule.
- Decide what a row opens (the task, or its Agent Card), what happens to waiting tasks in TODAY that the badge leaves out, and whether `dash#REVIEW Tasks` stays one step away.
- Without agent notes or with an invalid `agents:` config, say why the list is unavailable instead of showing an empty one.

---

\## Feature proposal

Clicking the REVIEW badge opens the waiting tasks grouped as needs you, failed, and to review, each with its agent's result.

The REVIEW lane epic (bob-cli-15t.1) ships the badge opening dash#REVIEW Tasks and records the richer list as a follow-up.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-16f: Open a grouped list of waiting tasks from the REVIEW badge [open]"]
```
