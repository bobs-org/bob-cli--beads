# Bead: bob-cli-19k.1.1 — Drafts stay as typed, and editor underlines really show

[Bead Pages](../README.md) / [bob-cli-19k.1](bob-cli-19k.1.md) / bob-cli-19k.1.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-19k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-19k.plan.md) · **Assignee:** `bob-cli-19k.1.1` · **Size:** medium
**Created:** 2026-12-28 11:37:00 EST
**Plan:** [202612/capture\_panel\_spellcheck.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_spellcheck.md)

## Description

underlines: in bob-mac-capture, turn off macOS rewriting in the draft editor and move every editor underline to the SwiftUI type that is actually drawn and cleared.

## Notes

[2026-12-28T17:05:50Z · bob-cli-19k.1.1] Implemented in bob-mac-capture: CaptureEditorUnderline owns every editor underline (SwiftUI Text.LineStyle, cleared with nil); autocorrect, text replacement, continuous spelling and grammar off; SASE diagnostics dash-dot. Verified: portable-check, Mac scratch bundle + typecheck-tests, docs-check, and an off-screen Mac probe showing patterns/colors reach the NSTextView and clear, with correction flags still off after typing. Next: Scripts/macos-ci-check, commit, --landed, then close. Note for later Mac phases: docs/capture-panel.md is at its 6000-word docs budget; trim before adding.

## Dependencies

- **Blocks:** [bob-cli-19k.1.4](bob-cli-19k.1.4.md) ◐ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-19k.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-19k.1.1.md) | [bob-cli-19k.1.1](bob-cli-19k.1.1.md) | 0 |
