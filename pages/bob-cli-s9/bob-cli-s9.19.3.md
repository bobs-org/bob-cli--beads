# Bead: bob-cli-s9.19.3 — Time-slice the burst refresh coordinator's flush

[Bead Pages](../README.md) / [bob-cli-s9.19](bob-cli-s9.19.md) / bob-cli-s9.19.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.land.md) · **Assignee:** `bob-cli-s9.19.3` · **Size:** medium
**Created:** 2026-12-04 04:01:46 EST
**Plan:** [202612/s9\_landing\_remainder.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/s9_landing_remainder.md)

## Description

burst-slicing: in bob-plugins, make the bob-ledger-tools burst coordinator run queued refresh lanes one per macrotask instead of in one synchronous flush, with fake-timer tests, a deploy, and a matched real-Obsidian background profile showing idle Long Tasks back near the pre-coordinator level.

## Dependencies

- **Blocks:** [bob-cli-s9.19.4](bob-cli-s9.19.4.md) ◐ · ⧖ 2026-12-04

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.3.md) | [bob-cli-s9.19.3](bob-cli-s9.19.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@902161c`](https://github.com/bobs-org/bob-plugins/commit/902161c0e8a35004b8857fdcaa2a3271c74d3265) | perf(ledger-tools): slice burst refresh lanes across tasks | [bob-cli-s9.19.3](bob-cli-s9.19.3.md) | 2026-12-04 04:23:07 EST |
