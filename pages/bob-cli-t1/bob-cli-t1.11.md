# Bead: bob-cli-t1.11 — Narrow the main-actor keystroke surface in CapturePanelModel

[Bead Pages](../README.md) / [bob-cli-t1](README.md) / bob-cli-t1.11

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j0.md) · **Assignee:** `bob-cli-t1.11` · **Size:** large
**Created:** 2026-12-02 09:13:16 EST
**Plan:** [202612/capture\_panel\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)

## Description

mac-main-actor: split the hot keystroke state (parse spans, completion and picker, preview) out of the 94-property CapturePanelModel into scoped observable sub-models so a keystroke stops invalidating every observed view. Move picker indexing and completion handling off the main actor behind generation guards.

## Notes

[2026-12-02T19:04:42Z · bob-cli-t1.11] Planning audit: no prior work notes on this phase; linked bob-mac-capture at eb6d9ef4 already contains mac-hold and scheduling work. The remaining broad observable state, rebuilding plainDraft getter, and main-actor presentation preparation are still present. Authored and validated sase_plan_capture_main_actor.md as a four-phase serial child epic (editor_state, preview_state, completion_state, presentation_worker), with the child land agent responsible for verified completion of this phase only. No implementation or memory files changed. No epic-symbol entries currently belong to bob-cli-t1.11.

## Dependencies

- **Depends on:** [bob-cli-t1.10](bob-cli-t1.10.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.13](bob-cli-t1.13.md) ◐ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.14](bob-cli-t1.14.md) ◐ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.md) | [bob-cli-t1.11](bob-cli-t1.11.md) | 0 |
