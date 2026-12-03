# Bead: bob-cli-t1.12 — Hidden-lazy refs refresh, staggered post-submit refreshes, cheaper panel show

[Bead Pages](../README.md) / [bob-cli-t1](README.md) / bob-cli-t1.12

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j0.md) · **Assignee:** `bob-cli-t1.12` · **Size:** small
**Created:** 2026-12-02 09:13:16 EST · **Closed:** 2026-12-02 10:50:57 EST
**Plan:** [202612/capture\_panel\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)

## Description

mac-background: make RefsLibrary and the note-goto watcher mark dirty while hidden and refresh on show, as the walk marks do. Stagger the post-submit refreshes, and skip the forced setFrame(display: true) on show when the content metrics are unchanged.

## Notes

[2026-12-02T15:50:32Z · bob-cli-t1.12--2] PROPOSED FOLLOW-UP: Investigate why exact-SHA macOS CI run 46911498930 for snapshot 663b8d7879a96f075563825867166451e6f43669 was cancelled before any steps ran (job had zero steps and empty logs), while clean-base run 46911374073 for b5393e280a5dac44e0d8f4cd1eaf7cac24125ee8 passed the full macOS 26 SwiftPM workflow. This appears to be a CI dispatch/runner cancellation to investigate; the clean-base comparison did not reproduce a code failure.

[2026-12-02T15:50:57Z · bob-cli-t1.12--2] Completed mac-background phase. The clean-base macOS CI run 46911374073 passed on b5393e280a5dac44e0d8f4cd1eaf7cac24125ee8 with build, tests, bundle, plist/signature verification, launch smoke test, and install/reinstall all green. The phase's Mac bundle and test-target typecheck succeeded, and portable-check passed. Snapshot run 46911498930 for 663b8d7879a96f075563825867166451e6f43669 was cancelled before any steps (zero steps and empty logs); the clean-base run completed successfully. Recorded that CI cancellation as a PROPOSED FOLLOW-UP on this phase. Epic-symbols reported no symbols.

## Dependencies

- **Blocks:** [bob-cli-t1.13](bob-cli-t1.13.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.14](bob-cli-t1.14.md) ◐ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t1.2](bob-cli-t1.2.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.12](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.12.md) | [bob-cli-t1.12](bob-cli-t1.12.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@b5393e2`](https://github.com/bobs-org/bob-mac-capture/commit/b5393e280a5dac44e0d8f4cd1eaf7cac24125ee8) | perf(capture): defer hidden refreshes and stagger show work | [bob-cli-t1.12](bob-cli-t1.12.md) | 2026-12-02 10:10:32 EST |
