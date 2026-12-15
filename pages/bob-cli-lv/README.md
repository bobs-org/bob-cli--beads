# Bead: bob-cli-lv — gcal: opt-in sync of Google's contacts-birthday layer (eventType: birthday) as context rows

[Bead Pages](../README.md) / bob-cli-lv

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-lr.land` · **Size:** large
**Created:** 2026-11-15 16:01:56 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-lu][1] | Contacts birthdays can repeat people already on the hand-kept Birthdays calendar; cross-calendar dedupe rules should cover both |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-lu/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Proposed by bob-cli-lr.5 (note #2), the enable-birthdays phase of epic bob-cli-lr
(plan:202611/gcal_calendar_marks.md). Filed by the bob-cli-lr land agent.

Google Calendar's sidebar shows a second "Birthdays" entry: the contacts-birthday layer,
built from Google Contacts. It is not a CalendarList calendar, so it cannot be added to
`gcal.calendars`. The Calendar API exposes those birthdays as events with
`eventType: birthday` on the primary calendar instead.

Add an opt-in (a `gcal` config key) that renders `eventType: birthday` events as
all-day context rows, with no checkbox, MEET, root, or ack. Decide how they are marked
so they read like the 🎂 Birthdays calendar rows, and how they dedupe against a
hand-kept Birthdays calendar that lists the same person.

\## Why out of scope

bob-cli-lr synced only the owned Birthdays calendar by id. It listed classifier and
`eventType` changes as v1 non-goals, and `docs/gcal.md` § Known limits says the
contacts-birthday layer is not syncable.

\## Evidence

- Plan § Context: "The second 'Birthdays' entry in Google's sidebar is the
  contacts-birthday layer. It is not in the CalendarList API and is out of scope."
- First check what `gog calendar events primary` returns for `eventType: birthday` today
  and how `src/native/gcal/classify.rs` treats it.

---

\## Feature proposal

A gcal config opt-in that renders eventType: birthday events from the primary calendar as marked all-day context rows.

bob-cli-lr made classifier and eventType changes v1 non-goals and synced only the owned Birthdays calendar by id.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-lv: gcal: opt-in sync of Google's contacts-birthday layer (eventType: birthday) as context rows [ready]"]
```
