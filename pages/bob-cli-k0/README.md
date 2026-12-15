# Bead: bob-cli-k0 — Split the gcal badges hash so private event notes reach rows with an edited title or time

[Bead Pages](../README.md) / bob-cli-k0

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ji.land` · **Size:** large
**Created:** 2026-11-10 22:21:38 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ji][1] | Epic that accepted the single badges-hash cost for private event notes |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ji/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-ji.6 (note #2) as a planned follow-up of epic bob-cli-ji (private event notes, plan 202611/private_gcal_event_notes.md § Follow-ups); triaged by the bob-cli-ji land agent.

\## Proposal
Split the single gcal row "badges" ownership hash in `src/native/gcal/plan.rs` into two spans: the Google link badges (📅/📹/📍) and the Bob-derived clock tag plus `[buffer::]`. Today a private event note changed after a row's birth reaches the buffer and clock tag only while the row's time, title, and badges are all untouched (documented as an accepted v1 cost in docs/gcal.md Known limits and in decisions:private-event-notes-beat-google-per-field "Cost"/"Reopens when"). With split hashes, a note edit would still update `[buffer::]`/`#off`/`#on` on a row whose title or time Bryan edited.

\## Notes
- Journal compatibility: old `gcal.row` records carry the single hash; the new reader must treat them conservatively.
- Update docs/gcal-notes.md, docs/gcal.md Known limits, and record a new decision per the decisions web rules (the existing record is immutable).

---

\## Feature proposal

Split the single gcal row badges hash into link badges vs clock tag + [buffer::] so a later private-note change still reaches edited rows

The bob-cli-ji plan accepted the single-hash cost for v1 and listed the split as an explicit follow-up outside the epic

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-k0: Split the gcal badges hash so private event notes reach rows with an edited title or time [ready]"]
```
