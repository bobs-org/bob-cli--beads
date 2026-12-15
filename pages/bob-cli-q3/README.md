# Bead: bob-cli-q3 — Meeting relation labels: notes from ⇄ notes in inverse display pair and a prep for label

[Bead Pages](../README.md) / bob-cli-q3

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-pw.land` · **Size:** medium
**Created:** 2026-11-25 08:15:59 EST

## Description

\## Feature proposal

Polish the meeting-notes relation vocabulary.

1. Add the display-only inverse pair `notes from` ⇄ `notes in` to the named inverse phrases (docs/task-relations.md "Inverse phrases" table and its bob-cli and bob-plugins implementations). An Event Task's LINKED FROM line would then read `notes in` instead of the `(chip) · notes from → this` fallback.
2. Support a `prep for` relation label so a prep document or task can be related to the meeting it prepares for.

Source: the "Deferred" section of plan:202611/meeting_notes_event_refs.md (epic bob-cli-pw).

---

\## Feature proposal

\## Feature proposal

Polish the meeting-notes relation vocabulary.

1. Add the display-only inverse pair `notes from` ⇄ `notes in` to the named inverse phrases (docs/task-relations.md "Inverse phrases" table and its bob-cli and bob-plugins implementations). An Event Task's LINKED FROM line would then read `notes in` instead of the `(chip) · notes from → this` fallback.
2. Support a `prep for` relation label so a prep document or task can be related to the meeting it prepares for.

Source: the "Deferred" section of plan:202611/meeting_notes_event_refs.md (epic bob-cli-pw).


Epic bob-cli-pw shipped the `notes from` relation with the existing fallback LINKED FROM display and explicitly deferred the inverse pair and the `prep for` label.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-q3: Meeting relation labels: notes from ⇄ notes in inverse display pair and a prep for label [ready]"]
```
