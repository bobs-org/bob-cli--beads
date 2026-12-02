# Bead: bob-cli-t1.11 — Narrow the main-actor keystroke surface in CapturePanelModel

[Bead Pages](../README.md) / [bob-cli-t1](README.md) / bob-cli-t1.11

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j0.md) · **Assignee:** `bob-cli-t1.11` · **Size:** large
**Created:** 2026-12-02 09:13:16 EST
**Plan:** [202612/capture\_panel\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)

## Description

mac-main-actor: split the hot keystroke state (parse spans, completion and picker, preview) out of the 94-property CapturePanelModel into scoped observable sub-models so a keystroke stops invalidating every observed view. Move picker indexing and completion handling off the main actor behind generation guards.

## Dependencies

- **Depends on:** [bob-cli-t1.10](bob-cli-t1.10.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.13](bob-cli-t1.13.md) ◐ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.14](bob-cli-t1.14.md) ◐ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.11/README.md) | [bob-cli-t1.11](bob-cli-t1.11.md) | 0 |
