# Bead: bob-cli-sx — Fold managed task logs by default in Obsidian (per-view fold design)

[Bead Pages](../README.md) / bob-cli-sx

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-sq.land` · **Size:** large
**Created:** 2026-12-01 18:32:19 EST

## Description

\## Feature proposal

Proposed by bob-cli-sq.7 (memory phase, note #2 PROPOSED FOLLOW-UP); triaged by the bob-cli-sq land agent.

Fold managed task logs (Cancel, Schedule, Work, Rotten, Reopen) by default in Obsidian, since log rows are most of the rows under live tasks (about 86% of the dotted rows under tasks were not notes in the December 2026 survey). A folded log header already shows its ` · n` entry count under task anatomy marks (bob-cli-sq log-marks phase, bob-plugins b3c3bfc3), so a default fold would leave a one-line, counted archive label.

Open design questions: fold state is per-view UI state (Live Preview vs Reading view, per pane, restored on reopen?), how it interacts with Obsidian's own fold persistence and with caret reveal, whether the Mac agenda follows, and whether it should be gated like the anatomy toggle.


The bob-cli-sq plan listed default-collapsed logs as out of scope: anatomy marks are display-only row marks, while fold state is per-view UI state that needs its own design.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sx: Fold managed task logs by default in Obsidian (per-view fold design) [ready]"]
```
