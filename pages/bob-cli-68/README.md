# Bead: bob-cli-68 — Click an idle-agenda task row to open the task in Obsidian

[Bead Pages](../README.md) / bob-cli-68

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-66.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-66.land.md) · **Size:** large
**Created:** 2026-10-09 22:08:25 EDT

## Description

Proposing bead: bob-cli-66.7 note #1 (epic bob-cli-66 closeout follow-up, triaged by bob-cli-66.land). In Bob Mac Capture's idle agenda (empty draft), clicking a resolved task row opens that task in Obsidian through the existing ObsidianOpenURL helper. Use the row's bob-provided relative_target and block_id from bob capture-pomodoros --tasks. The app must stay a thin client: no vault reads. Focus and panel-dismiss behavior must be decided, and the row needs hover and accessibility affordances.

---

\## Feature proposal

In Bob Mac Capture's idle agenda (empty draft), clicking a resolved task row opens that task in Obsidian through the existing ObsidianOpenURL helper. Use the row's bob-provided relative_target and block_id from bob capture-pomodoros --tasks. The app must stay a thin client: no vault reads. Focus and panel-dismiss behavior must be decided, and the row needs hover and accessibility affordances.

Plan plan:202610/idle_capture_pomodoro_agenda.md (epic bob-cli-66) settled the v1.1 agenda interactions as out of scope: keyboard focus never leaves the editor and rows are read-only in v1. The accepted decision decisions:idle-capture-shows-ledger-agenda lists row clicks, keyboard navigation, and ⌘1…9 insertion under 'Reopens when', so this work should revisit that record.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-68: Click an idle-agenda task row to open the task in Obsidian [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
