# Bead: bob-cli-t1.10 — Hold the last good card and rows; never spinner-blank per keystroke

[Bead Pages](../README.md) / [bob-cli-t1](README.md) / bob-cli-t1.10

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j0.md) · **Assignee:** `bob-cli-t1.10` · **Size:** medium
**Created:** 2026-12-02 09:13:16 EST
**Plan:** [202612/capture\_panel\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)

## Description

mac-hold: stop scheduleAnalysis from blanking the preview before the debounce. Keep the last good card and rows visible in an explicit updating state (styled per updating_cue) until the current draft's answer lands, never clear outputs on caret-only moves, and keep every stale-preview submit guard intact.

## Dependencies

- **Blocks:** [bob-cli-t1.11](bob-cli-t1.11.md) ◐ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.14](bob-cli-t1.14.md) ◐ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t1.9](bob-cli-t1.9.md) ◐ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.10/README.md) | [bob-cli-t1.10](bob-cli-t1.10.md) | 0 |
