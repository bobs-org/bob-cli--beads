# Bead: bob-cli-6a — Cmd+1..9 inserts the Nth idle-agenda link into the capture draft

[Bead Pages](../README.md) / bob-cli-6a

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-66.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-66.land.md) · **Size:** large
**Created:** 2026-10-09 22:08:32 EDT

## Description

Proposing bead: bob-cli-66.7 note #3 (epic bob-cli-66 closeout follow-up, triaged by bob-cli-66.land). With the idle agenda showing, Cmd+1 through Cmd+9 insert the Nth agenda Task Link (in the numbering bob reports) into the draft, so a user can reference a queued task without retyping it. The number-to-link mapping must come from bob's capture-pomodoros --tasks payload, and the shortcuts must not collide with existing panel shortcuts.

---

\## Feature proposal

With the idle agenda showing, Cmd+1 through Cmd+9 insert the Nth agenda Task Link (in the numbering bob reports) into the draft, so a user can reference a queued task without retyping it. The number-to-link mapping must come from bob's capture-pomodoros --tasks payload, and the shortcuts must not collide with existing panel shortcuts.

Plan plan:202610/idle_capture_pomodoro_agenda.md (epic bob-cli-66) settled the v1.1 agenda interactions as out of scope: keyboard focus never leaves the editor and rows are read-only in v1. The accepted decision decisions:idle-capture-shows-ledger-agenda lists row clicks, keyboard navigation, and ⌘1…9 insertion under 'Reopens when', so this work should revisit that record.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-6a: Cmd+1..9 inserts the Nth idle-agenda link into the capture draft [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
