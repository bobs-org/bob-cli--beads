# Bead: bob-cli-vg.7.1.2 — Wire Change Parent into Bob Refs and verify it on macOS

[Bead Pages](../README.md) / [bob-cli-vg.7.1](bob-cli-vg.7.1.md) / bob-cli-vg.7.1.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-vg.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.md) · **Assignee:** `bob-cli-vg.7.1.2` · **Size:** medium
**Created:** 2026-12-07 03:43:21 EST
**Plan:** [202612/refs\_change\_parent.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/refs_change_parent.md)

## Description

reparent-panel: integrate the card with the shared target cache, menu and keyboard routing, debounced previews, a serialized mutation lane, refresh and move-back; update docs and the already-authorized Ref Panel glossary, and verify macOS CI.

## Notes

[2026-12-07T13:35:20Z · bob-cli-vg.7.1.2] reparent-panel implemented. AppKit wiring: .changeParent menu item (Rename..Link to Today, capability-gated), Cmd-Shift-M chord + isMoveBack router, Change Parent card view with filter/rows/consequence strip, debounced (100ms) latest-wins preview worker, serialized mutation lane (reparentApply/moveBack, busy vs scan/rename), refresh+reselect, completion banner with single-shot Cmd-Z move-back (native undo preserved), Esc ladder dismiss, AppDelegate target-cache publication + config reset/reprobe, docs (refs.md Change Parent card, protocol.md command/field/compat row), glossary ref-panel updated + memory init. Evidence: portable swift test 3183 pass/0 fail (athena), Mac scratch bundle.sh + typecheck-tests green (fixed 1 real error: dup accessibility const), just docs-check green (refs 5999/protocol 5998/keyboard 5996 words, all under caps), Mac release timing p95 2.1ms@1k/4.6ms@4k targets (16ms budget). PENDING: snapshot macos-ci-check (staged monitor), host commit, exact-SHA ci.yml watch, then close.

[2026-12-07T14:08:26Z · bob-cli-vg.7.1.2--1] Fixed 14 RefsReparentPanelTests failures: support() cleared the shared target cache via updateRefsConfiguration and never re-published, so every preview waited on empty targets (reparentCalls stayed 0). support() now re-publishes cached targets after the capability probe; supportWithoutTargets covers the one missing-snapshot test. Re-running macos-ci-check.

## Dependencies

- **Depends on:** [bob-cli-vg.7.1.1](bob-cli-vg.7.1.1.md) ✓ · ⧖ 2026-12-07

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vg.7.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.1.2.md) | [bob-cli-vg.7.1.2](bob-cli-vg.7.1.2.md) | 0 |
