# Bead: bob-cli-121.2 — Hold-Option Peek quasimode

[Bead Pages](../README.md) / [bob-cli-121](README.md) / bob-cli-121.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9z.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9z.plan.md) · **Assignee:** `bob-cli-121.2` · **Size:** medium
**Created:** 2026-12-21 15:29:52 EST
**Plan:** [202612/capture\_panel\_see\_through\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_see_through_1.md)

## Description

peek: In bob-mac-capture, add a pure CapturePeekPolicy state machine in CaptureCore, testable on Linux. The controller wires it through the existing local event monitor so that holding Option alone fades the capture panel to a ghost, and every exit restores the panel instantly and idempotently. Also adds the Hold Option to peek toggle, Reduce Motion handling, keyboard and panel docs, and the conditional decision record.

## Dependencies

- **Depends on:** [bob-cli-121.1](bob-cli-121.1.md) ◐ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-121.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-121.2/README.md) | [bob-cli-121.2](bob-cli-121.2.md) | 0 |
