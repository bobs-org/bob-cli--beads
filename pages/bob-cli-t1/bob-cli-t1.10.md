# Bead: bob-cli-t1.10 — Hold the last good card and rows; never spinner-blank per keystroke

[Bead Pages](../README.md) / [bob-cli-t1](README.md) / bob-cli-t1.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j0.md) · **Assignee:** `bob-cli-t1.10` · **Size:** medium
**Created:** 2026-12-02 09:13:16 EST · **Closed:** 2026-12-02 13:55:18 EST
**Plan:** [202612/capture\_panel\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)

## Description

mac-hold: stop scheduleAnalysis from blanking the preview before the debounce. Keep the last good card and rows visible in an explicit updating state (styled per updating_cue) until the current draft's answer lands, never clear outputs on caret-only moves, and keep every stale-preview submit guard intact.

## Notes

[2026-12-02T18:55:06Z · bob-cli-t1.10] PROPOSED FOLLOW-UP: docs-check search smoke 1/141 fails on query note_goto expected under /reference/capture-syntax/#double-slash-picker; lint, generated drift, Zensical, URLs, and lychee passed. Failure is bob-cli capture-syntax, not mac-hold docs (possibly bob-cli-sz).

[2026-12-02T18:55:18Z · bob-cli-t1.10] mac-hold landed in bob-mac-capture: scheduleAnalysis keeps the last-good card in .updating (dim + header glyph after 120 ms) instead of spinner-blanking; caret-only keeps .ready; footer/Return use previewAuthorizesActions (never the held card). updating_cue=dim. Verified: just portable-check (3012 tests, CapturePreviewHoldTests green); Mac scratch bundle + typecheck-tests PASS BobMacCaptureTests/CaptureCoreTests/RefsCoreTests/InstallHelperTests; docs lint/build/urls passed. Hosted XCTest still CI-only. No --epic-symbol leftovers. Did not close parent bob-cli-t1.

## Dependencies

- **Blocks:** [bob-cli-t1.11](bob-cli-t1.11.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.14](bob-cli-t1.14.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t1.9](bob-cli-t1.9.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.10/README.md) | [bob-cli-t1.10](bob-cli-t1.10.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@eb6d9ef`](https://github.com/bobs-org/bob-mac-capture/commit/eb6d9ef4e5407e31b30e8ad2ba8220612035a16a) | feat(capture): hold the last-good preview card across keystrokes | [bob-cli-t1.10](bob-cli-t1.10.md) | 2026-12-02 13:56:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sr.13][1] | Check whether the hold commit's phase tracks its master CI failures | 1 |
| read-by | [agent:bob-cli-t1.10][2] | Confirm the phase closed after finalizer keep on the linked repo | 6 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sr.13/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.10/README.md

<!-- sase:referenced-by:end -->
