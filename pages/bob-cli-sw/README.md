# Bead: bob-cli-sw — Bob Mac Capture task-anatomy parity: additive anatomy field on agenda/preview rows and Swift gutter marks

[Bead Pages](../README.md) / bob-cli-sw

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-sq.land` · **Size:** large
**Created:** 2026-12-01 18:32:07 EST

## Description

\## Feature proposal

Proposed by bob-cli-sq.7 (memory phase, note #1 PROPOSED FOLLOW-UP); triaged by the bob-cli-sq land agent.

Bring task-anatomy marks to Bob Mac Capture so agenda and preview rows draw the same role marks Obsidian now draws (only note bullets look like plain bullets; link lines, Gmail wires, log headers and log rows get their own quiet marks).

- bob-cli: add an additive `anatomy` field (role/kind/origin/owner_state) to `capture-pomodoros --tasks` agenda lines and to capture JSON preview rows, sourced from `src/native/task_anatomy.rs` (`task_anatomy` is pure and already shaped for this; nothing consumes it in production yet). Additive only, so no `!`.
- bob-mac-capture: decode the field leniently (unknown roles stay neutral), draw the gutter marks in Swift from bob's classification (never from bytes, per decisions:mac-capture-is-a-thin-client), and watch the exact-SHA macOS CI run.
- Note the agenda JSON `log` field can already carry `"reopen"` since bob-cli ca6cc4f1; Mac decodes it to `.other`, so Reopen Log rows get no dedicated header/chip treatment today. Parity should give Reopen its own kind.
- Contract and glyph geometry: `docs/task-anatomy.md`, `decisions:task-block-anatomy`.


The bob-cli-sq plan put Mac parity explicitly out of scope ("Bob Mac Capture parity ... needs its own design: an additive anatomy field on agenda and preview lines, Swift gutter drawing, and exact-SHA macOS CI"). It spans bob-cli JSON and the macOS repo with its own CI gate.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sw: Bob Mac Capture task-anatomy parity: additive anatomy field on agenda/preview rows and Swift gutter marks [ready]"]
```
