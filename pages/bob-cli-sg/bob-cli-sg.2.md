# Bead: bob-cli-sg.2 — Mac Capture applies newline edits on Ctrl+J

[Bead Pages](../README.md) / [bob-cli-sg](README.md) / bob-cli-sg.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.gp.f0.f0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.gp.f0.f0.md) · **Assignee:** `bob-cli-sg.2` · **Size:** medium
**Created:** 2026-11-30 17:12:46 EST
**Plan:** [202611/ctrl\_j\_close\_log\_bullet.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/ctrl_j_close_log_bullet.md)

## Description

mac_ctrl_j: decode `newline_edits` tolerantly, resolve the edit for a collapsed caret against a fresh parse, and apply it as one native Ctrl+J text edit. Otherwise Ctrl+J keeps its current behavior. Includes Swift tests, keyboard docs, and macOS CI.

## Dependencies

- **Depends on:** [bob-cli-sg.1](bob-cli-sg.1.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sg.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sg.2/README.md) | [bob-cli-sg.2](bob-cli-sg.2.md) | 0 |
