# Bead: bob-cli-o0 — Bob Mac Capture: show today's intentions from bob's capture/periods JSON

[Bead Pages](../README.md) / bob-cli-o0

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-nh.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-nh.land.md) · **Size:** large
**Created:** 2026-11-20 10:52:20 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-66][1] | The idle Pomodoro agenda epic owns the empty Bob Mac Capture panel where an intentions line would most likely render. |
| related | [bead:bob-cli-ny][2] | Retiring the derived capture-pomodoros headline key must coordinate with the Mac intentions panel, a consumer of that JSON. |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-66/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ny/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Show the current day's (and optionally the week's) intentions in Bob Mac Capture, delivering Bryan's open vault task `bob.md ^current-intentions` (Blocked on `^intentions`, which bob-cli-nh delivered). bob already exposes the data: `bob capture-pomodoros --tasks` JSON carries top-level `intentions` (display strings, empty when none) and the derived `headline` (docs/capture.md), and `bob periods show <day|week> -f json` returns `intentions`, `summary`, and `reflection`. The Mac app stays a thin client (decisions:mac-capture-is-a-thin-client): it renders what bob returns and never reads the vault.

Proposed scope: decide placement (likely the idle agenda header) with Bryan, render the intentions from the existing JSON (no new bob contract unless the week's intentions are wanted, in which case extend capture-pomodoros additively), add Mac tests, and coordinate with the bob-mac-capture repo's CI gate.


plan:202611/period_intentions.md lists "Mac intentions panel" as Out of scope: bob-cli-nh delivered the stored fields, the bob JSON, and the Obsidian intention card, not Bob Mac Capture UI. Proposed by bob-cli-nh.8 note #4; triaged by the bob-cli-nh land agent.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-o0: Bob Mac Capture: show today's intentions from bob's capture/periods JSON [ready]"]
```
