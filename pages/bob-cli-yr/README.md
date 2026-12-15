# Bead: bob-cli-yr — Counted-range plugin closes sample the witness clock per row, so one gesture can stamp different minutes

[Bead Pages](../README.md) / bob-cli-yr

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md) · **Size:** small
**Created:** 2026-12-15 09:06:46 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ys][1] | Rust twin: both fix one clock per multi-row close gesture (decisions:task-log-entries-are-stamped-at-write) |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ys/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-y6.11.1.2 (PROPOSED FOLLOW-UP note #2), recorded as bob-cli-y6 DISCOVERED ISSUE #3, triaged by the bob-cli-y6 land agent. The per-row clock predates the epic; each row's minute is still its own true write minute.

---

\## Bug

- **Location:** `bob-plugins plugins/task-status-cycler/src/150-plugin-commands.js counted loop; src/180-plugin-editor-edits.js setActiveCheckboxStatusLocalWithTaskMetadata; src/199f-tasks-command-instants.js sampleTasksCommandInstant`

In bob-plugins master 1b03da71, a counted-range close (e.g. `3` + Ctrl+Enter over three rows) runs the per-row local close `setActiveCheckboxStatusLocalWithTaskMetadata` (task-status-cycler `src/180-plugin-editor-edits.js`) and, for Tasks-command closes, `sampleTasksCommandInstant` (`src/199f-tasks-command-instants.js:134`). Each samples `getWitnessClock()` (`src/199e-plugin-task-instants.js`) once per row, as `getCompletionDateString` already sampled the date per row before bob-cli-y6. An N-row close that straddles a minute boundary can stamp rows a minute apart (or, at midnight, different dates).

Fix: sample one clock in the counted loop (`src/150-plugin-commands.js`) and thread it to every row's date and minute, per decisions:task-log-entries-are-stamped-at-write (one stamp per gesture).


Low: rows of one multi-row close can carry closed_at minutes (or dates at midnight) one apart.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-yr: Counted-range plugin closes sample the witness clock per row, so one gesture can stamp different minutes [ready]"]
```
