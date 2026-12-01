# Bead: bob-cli-s9.15.1.1 — Shared editor facts and incremental decoration support

[Bead Pages](../README.md) / [bob-cli-s9.15.1](bob-cli-s9.15.1.md) / bob-cli-s9.15.1.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.md) · **Assignee:** `bob-cli-s9.15.1.1` · **Size:** medium
**Created:** 2026-12-01 16:52:05 EST
**Plan:** [202612/plugin\_editor\_hot\_path.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_editor_hot_path.md)

## Description

editor-core: establish shared visible-line facts, document-fact caching, selection invalidation, and meaningful CPU/correctness probes without changing feature semantics.

## Notes

[2026-12-01T22:27:18Z · bob-cli-s9.15.1.1] Unchanged-workload baseline before production edits: athena, SHA 52934af1650fbb01060701047cf6e42ec8239ffd, Node v20.19.2, process.cpuUsage; fixture 2,000 daily-note lines (182 chips) plus 127 bank-note lines, visible 0–199 then 1,800–1,999; 3 warmups and 7 batches of 20 operations. Run 1 load 6.0/8.7/11.1: typing best/median/p95 10.83/11.81/15.52 ms, cursor 11.30/11.76/12.60 ms, first use 41.14 ms. Run 2 load 6.4/8.7/11.0: typing 11.35/13.26/15.35 ms, cursor 11.03/11.72/13.20 ms, first use 43.40 ms. Run 3 load 6.6/8.7/11.0: typing 11.97/12.99/15.65 ms, cursor 11.16/11.52/12.16 ms, first use 44.96 ms. All three runs passed the existing 14 ms best-of-batch gates.

## Dependencies

- **Blocks:** [bob-cli-s9.15.1.2](bob-cli-s9.15.1.2.md) ◐ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.15.1.3](bob-cli-s9.15.1.3.md) ◐ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.15.1.4](bob-cli-s9.15.1.4.md) ◐ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.15.1.5](bob-cli-s9.15.1.5.md) ◐ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.15.1.6](bob-cli-s9.15.1.6.md) ◐ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.15.1.7](bob-cli-s9.15.1.7.md) ◐ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.1.md) | [bob-cli-s9.15.1.1](bob-cli-s9.15.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@33b4bfe`](https://github.com/bobs-org/bob-plugins/commit/33b4bfe162758e54f8ede8bfdbf69df697ba6576) | perf(editor): share facts and update priority marks incrementally | [bob-cli-s9.15.1.1](bob-cli-s9.15.1.1.md) | 2026-12-01 17:57:28 EST |
