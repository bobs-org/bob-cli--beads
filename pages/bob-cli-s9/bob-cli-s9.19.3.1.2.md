# Bead: bob-cli-s9.19.3.1.2 — Attribute idle Long Tasks to burst lanes in the Obsidian profiler

[Bead Pages](../README.md) / [bob-cli-s9.19.3.1](bob-cli-s9.19.3.1.md) / bob-cli-s9.19.3.1.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.19.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.3.md) · **Assignee:** `bob-cli-s9.19.3.1.2` · **Size:** medium
**Created:** 2026-12-04 12:33:16 EST
**Plan:** [202612/burst\_long\_task\_remainder.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/burst_long_task_remainder.md)

## Description

lane-trace: in bob-plugins, add an opt-in --lane-trace to obsidian-perf.cjs and run-obsidian-perf-repeat.cjs that times every burst-coordinator lane run from outside the plugin, and reports idle Long Tasks, Long Tasks that overlap a lane run, and per-lane totals in the sanitized reports, with tests.

## Dependencies

- **Blocks:** [bob-cli-s9.19.3.1.3](bob-cli-s9.19.3.1.3.md) ◐ · ⧖ 2026-12-04

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.3.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.3.1.2/README.md) | [bob-cli-s9.19.3.1.2](bob-cli-s9.19.3.1.2.md) | 0 |
