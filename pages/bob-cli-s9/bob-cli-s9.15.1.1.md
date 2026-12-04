# Bead: bob-cli-s9.15.1.1 — Shared editor facts and incremental decoration support

[Bead Pages](../README.md) / [bob-cli-s9.15.1](bob-cli-s9.15.1.md) / bob-cli-s9.15.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.md) · **Assignee:** `bob-cli-s9.15.1.1` · **Size:** medium
**Created:** 2026-12-01 16:52:05 EST · **Closed:** 2026-12-01 18:22:53 EST
**Plan:** [202612/plugin\_editor\_hot\_path.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_editor_hot_path.md)

## Description

editor-core: establish shared visible-line facts, document-fact caching, selection invalidation, and meaningful CPU/correctness probes without changing feature semantics.

## Notes

[2026-12-01T22:27:18Z · bob-cli-s9.15.1.1] Unchanged-workload baseline before production edits: athena, SHA 52934af1650fbb01060701047cf6e42ec8239ffd, Node v20.19.2, process.cpuUsage; fixture 2,000 daily-note lines (182 chips) plus 127 bank-note lines, visible 0–199 then 1,800–1,999; 3 warmups and 7 batches of 20 operations. Run 1 load 6.0/8.7/11.1: typing best/median/p95 10.83/11.81/15.52 ms, cursor 11.30/11.76/12.60 ms, first use 41.14 ms. Run 2 load 6.4/8.7/11.0: typing 11.35/13.26/15.35 ms, cursor 11.03/11.72/13.20 ms, first use 43.40 ms. Run 3 load 6.6/8.7/11.0: typing 11.97/12.99/15.65 ms, cursor 11.16/11.52/12.16 ms, first use 44.96 ms. All three runs passed the existing 14 ms best-of-batch gates.

[2026-12-01T23:22:22Z · bob-cli-s9.15.1.1--1] Verification and deployment evidence: on clean linked checkout SHA e19220198b0eb22c0249e15c070093ab54e7f2d4, npm run build passed in the monitored run; npm run validate passed (12/12 manifests); BOB_CLI_DIR=<workspace> npm run docs:check passed (449 passed, 1 skipped). The full npm test run exposed the editor CPU gate failure; a task-link warm-viewport CPU guard also failed once in the full suite but its isolated file passed. bob plugins sync --repo <linked bob-plugins checkout> --no-pull succeeded with 0 copied and 34 unchanged. xvfb-run -a npm run smoke:obsidian -- --deployed-vault /home/bryan/bob passed: layout-ready 338 ms, heap peak 78.6 MiB, all four editor cases, and zero exceptions, rejections, or crash artifacts.

[2026-12-01T23:22:27Z · bob-cli-s9.15.1.1--1] PROPOSED FOLLOW-UP: Triage the editor-update CPU budget overage already noted by bob-cli-sq.5 — on clean SHA e19220198b0eb22c0249e15c070093ab54e7f2d4, three isolated runs still failed the 14 ms gate (typing bests 14.11, 13.92, 14.17 ms; cursor bests 17.46, 14.01, 14.22 ms). The gate does not register priority marks and includes renderer families owned by later epic phases; bob-cli-sq.5 recorded a prior clean-HEAD 14.74 ms failure and no matching task bead. Epic land agent should consolidate and investigate this existing gate issue without changing the budget in this phase.

[2026-12-01T23:22:53Z · bob-cli-s9.15.1.1--1] Verified source build, validate, docs check, post-sync smoke, and recorded the clean-checkout CPU-gate overage as a proposed follow-up; bob plugins sync found 34 files unchanged, and epic-symbols had no leftovers.

## Dependencies

- **Blocks:** [bob-cli-s9.15.1.2](bob-cli-s9.15.1.2.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.15.1.3](bob-cli-s9.15.1.3.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.15.1.4](bob-cli-s9.15.1.4.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.15.1.5](bob-cli-s9.15.1.5.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.15.1.6](bob-cli-s9.15.1.6.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.15.1.7](bob-cli-s9.15.1.7.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.1.md) | [bob-cli-s9.15.1.1](bob-cli-s9.15.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@33b4bfe`](https://github.com/bobs-org/bob-plugins/commit/33b4bfe162758e54f8ede8bfdbf69df697ba6576) | perf(editor): share facts and update priority marks incrementally | [bob-cli-s9.15.1.1](bob-cli-s9.15.1.1.md) | 2026-12-01 17:57:28 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.2][1] | Need editor-core deliverable to build upon | 1 |
| read-by | [agent:bob-cli-s9.15.1.3][2] | Need editor-core CPU gate outcome and any PROPOSED FOLLOW-UP for the 14ms budget | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.3/README.md

<!-- sase:referenced-by:end -->
