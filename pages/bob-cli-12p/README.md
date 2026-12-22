# Bead: bob-cli-12p — Let bob gmail sync mark a same-day reply on unheld Next and In Progress email tasks

[Bead Pages](../README.md) / bob-cli-12p

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.a5.plan--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.a5.plan.md) · **Size:** large
**Created:** 2026-12-22 07:05:54 EST

## Description

Follow-up approved with `plan:202612/gmail_task_envelope_1.md` (reviewer decision `lane_reply_followup = yes`).

\## What is missing

`[fresh::]` holds only a date. The reply badge and the new Gmail task indicator both ask whether the reply is newer than the stamp, so a reply that arrives later on the day a Next `[*]` or In Progress `[/]` task was confirmed fires neither. It stays dark until that lane's next review. Ready and held rows do not have this gap, because `bob gmail sync` already writes `[unblocked:: today]` when it lifts or resurfaces them.

The limit is documented in bob-cli `docs/mail-link-marks.md`, "Gmail task indicator", as "Known limit" and as vector GI4.

\## Proposal

Let `bob gmail sync` record a same-day counted reply on unheld Next and In Progress rows, so the badge and the indicator light on the same day. The display side already accepts `[unblocked:: today]` with a same-day reply (vector GI3), so no plugin change is expected.

\## Needs a decision first

`decisions:unblocked-tasks-resurface-as-ticklers` skips the `[unblocked::]` write for a row that lands in Next or Pending. This proposal narrows that rule. It needs its own decision record and Bryan's approval before any code lands. The plan for it should also say what the marker does to the row's place in the review walk.

---

\## Feature proposal

bob gmail sync records a same-day counted reply on unheld Next and In Progress rows, so the reply badge and the Gmail task indicator light the same day.

The indicator plan is display only. This changes what the sync writes and narrows decisions:unblocked-tasks-resurface-as-ticklers, so it needs its own decision record and Bryan's approval.

## References

- [plan:202612/gmail\_task\_envelope\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gmail_task_envelope_1.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-12p: Let bob gmail sync mark a same-day reply on unheld Next and In Progress email tasks [open]"]
```
