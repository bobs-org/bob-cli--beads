# Bead: bob-cli-121.1 — Frosted capture panel shell with accessibility fallbacks

[Bead Pages](../README.md) / [bob-cli-121](README.md) / bob-cli-121.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9z.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9z.plan.md) · **Assignee:** `bob-cli-121.1` · **Size:** medium
**Created:** 2026-12-21 15:29:52 EST
**Plan:** [202612/capture\_panel\_see\_through\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_see_through_1.md)

## Description

frost: In bob-mac-capture, replace the capture panel's opaque window background with a behind-window frosted backdrop. It is installed as a SwiftUI background representable at the CapturePanelView root and never re-parents panel.contentView. It also adds the live Reduce Transparency and Increase Contrast fallbacks, 0.5 pt well hairlines, shadow tracking on height changes, the Translucent background toggle, the hidden backdrop key, docs, hosted tests, and the lane-cost statement.

## Dependencies

- **Blocks:** [bob-cli-121.2](bob-cli-121.2.md) ◐ · ⧖ 2026-12-21
