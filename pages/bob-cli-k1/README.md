# Bead: bob-cli-k1 — Add a "This and following" scope for private event notes on recurring events

[Bead Pages](../README.md) / bob-cli-k1

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ji.land` · **Size:** large
**Created:** 2026-11-10 22:21:51 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ji][1] | Epic that shipped event and series note scopes |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ji/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-ji.6 (note #4) as a planned follow-up of epic bob-cli-ji (plan 202611/private_gcal_event_notes.md § Follow-ups); triaged by the bob-cli-ji land agent.

\## Proposal
Add a third private-event-note scope, "This and following", for recurring Google events: a note that applies from one occurrence onward (for example after a series changes location). v1 ships only `scope: event` (one occurrence) and `scope: series` (all events, keyed by Google's recurringEventId). Google models "this and following" edits by splitting the series into a new recurringEventId, so a design must decide whether to key on the split series or on (series, from-date) and how precedence slots between event and series layers.

\## Where
`src/native/gcal/journal.rs` (NoteScope, fold), `model.rs::apply_notes` precedence, `note.rs` scope prompt / `-s`, write JSON `scope`, docs/gcal-notes.md, and the Mac Event note scope control in bob-mac-capture.

---

\## Feature proposal

A third private-event-note scope that applies from one recurring occurrence onward, matching Google's this-and-following series split

The bob-cli-ji plan shipped This event and All events in v1 and listed this-and-following as an explicit follow-up

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-k1: Add a \"This and following\" scope for private event notes on recurring events [ready]"]
```
