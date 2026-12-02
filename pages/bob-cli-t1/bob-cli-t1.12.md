# Bead: bob-cli-t1.12 — Hidden-lazy refs refresh, staggered post-submit refreshes, cheaper panel show

[Bead Pages](../README.md) / [bob-cli-t1](README.md) / bob-cli-t1.12

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j0.md) · **Assignee:** `bob-cli-t1.12` · **Size:** small
**Created:** 2026-12-02 09:13:16 EST
**Plan:** [202612/capture\_panel\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)

## Description

mac-background: make RefsLibrary and the note-goto watcher mark dirty while hidden and refresh on show, as the walk marks do. Stagger the post-submit refreshes, and skip the forced setFrame(display: true) on show when the content metrics are unchanged.

## Dependencies

- **Blocks:** [bob-cli-t1.13](bob-cli-t1.13.md) ◐ · ⧖ 2026-12-02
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
