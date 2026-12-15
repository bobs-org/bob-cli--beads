# Bead: bob-cli-6b — Plan-budget capsules in the idle-agenda title row

[Bead Pages](../README.md) / bob-cli-6b

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-66.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-66.land.md) · **Size:** large
**Created:** 2026-10-09 22:08:36 EDT · **Closed:** 2026-10-23 17:17:12 EDT

## Description

Proposing bead: bob-cli-66.7 note #4 (epic bob-cli-66 closeout follow-up, triaged by bob-cli-66.land). Add bob plan budget capsules (for example, remaining Pomodoro budget for the day) to the idle agenda's title row next to the 'N done · Xh Ym' summary. The facts must come from a bob JSON interface, never from app-side vault reads, and must fit the title row's quiet tertiary style.

---

\## Feature proposal

Add bob plan budget capsules (for example, remaining Pomodoro budget for the day) to the idle agenda's title row next to the 'N done · Xh Ym' summary. The facts must come from a bob JSON interface, never from app-side vault reads, and must fit the title row's quiet tertiary style.

Plan plan:202610/idle_capture_pomodoro_agenda.md (epic bob-cli-66) settled the v1.1 agenda interactions as out of scope: keyboard focus never leaves the editor and rows are read-only in v1. The accepted decision decisions:idle-capture-shows-ledger-agenda lists row clicks, keyboard navigation, and ⌘1…9 insertion under 'Reopens when', so this work should revisit that record.

## Notes

[2026-10-23T21:17:12Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): shipped by bob-cli 60297c26 (idle agenda budget output) and bob-mac-capture daf70c2 (plan 202610/idle_agenda_budget_meters.md). Theme and Task Link budget capsules render as a .planBudget row under the title row (CaptureAgendaView.swift:442).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-6b: Plan-budget capsules in the idle-agenda title row [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
