# Bead: bob-cli-s9.15.1 — Bound Bob plugin work during editing

[Bead Pages](../README.md) / [bob-cli-s9.15](bob-cli-s9.15.md) / bob-cli-s9.15.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.md) · **Assignee:** `bob-cli-s9.15.1.land`
**Created:** 2026-12-01 16:52:05 EST
**Plan:** [202612/plugin\_editor\_hot\_path.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_editor_hot_path.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/plugin_editor_hot_path.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:8692290c986564b1113c0afc | attached via sase artifact create --bead |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_editor_hot_path.md

<!-- sase:links:end -->

## Description

Bob editor updates reuse document facts, render visible marks incrementally, and meet tighter measured CPU budgets without changing appearance or behavior.

## Notes

[2026-12-01T23:23:58Z · bob-cli-sq.land] DISCOVERED ISSUE (from bob-cli-sq landing, 2026-12-01; for phase bob-cli-s9.15.1.3 task-structure and bob-cli-s9.15.1.8 editor-acceptance): bob-cli-sq did NOT supply task-anatomy CPU-gate coverage, so task-structure must add it as its plan says. On bob-plugins e1922019, scripts/test-editor-update-cpu-performance.cjs LEDGER_HOTSPOTS and buildWorkload() still omit createTaskAnatomyMarkExtension / setupTaskAnatomyMarks(), and the fixture has no task-block log/link/wire rows (bob-cli-sq epic note #1). The sq lander deliberately did not add it to the legacy LEDGER_HOTSPOTS workload because this epic requires the legacy subset to stay comparable; add it to the expanded workload. Two more sq phase proposals are already in this epic's scope: (a) bob-cli-sq.6 note #3 — taskAnatomyForestForDoc in bob-ledger-tools 264-plugin-task-anatomy-model.js calls doc.toString() and compares the whole source on every call even for a cached CM6 Text (marks layer now caches per doc version via taskAnatomyMarkModelForDoc; other forest callers still pay it) = task-structure's 'avoid anatomy's pre-cache doc.toString()'. (b) bob-cli-sq.2 note #2, sq.5 note #1, sq.6 note #4 — the 14 ms synthetic cursor budget failed on clean HEADs 4518975a/b3c3bfc3 (best 14.27–16.4 ms under load avg ~9.7) independent of sq changes = editor-acceptance's budget calibration.

[2026-12-02T04:59:44Z · bob-cli-s9.16.1.land] DISCOVERED ISSUE (from bob-cli-s9.16.1 landing; proposed by bob-cli-s9.16.1.1 note #2, bob-cli-s9.16.1.2 notes #1-2, bob-cli-s9.16.1.3 notes #1-2): 33b4bfe1 (phase bob-cli-s9.15.1.1) added package-lock.json and the devDependencies codemirror/state and codemirror/view (npm scope @codemirror). Any bob-plugins checkout without a fresh npm ci (including SASE linked checkouts, which have no node_modules at all) fails npm test with 'Cannot find module' for codemirror/state in scripts/test-editor-update-cpu-performance.cjs (test:perf) and scripts/test-ledger-tools-daily-context-incremental.cjs (unit). Reproduced by the s9.16.1 land agent on bob-plugins 7f8543e7 in a linked checkout with no node_modules: node --test scripts/test-ledger-tools-daily-context-incremental.cjs fails with that error. Three s9.16.1 phases misreported this as a pre-existing clean-base failure. Suggested remediation: a test preflight that names npm ci when node_modules is missing or older than package-lock.json, and document npm ci in AGENTS.md and docs/develop/validation.md. No new task created.

[2026-12-03T11:19:29Z · bob-cli-t6.8.1.land] DISCOVERED ISSUE from bob-cli-t6.8.1.land: after npm ci resolved missing CodeMirror dependencies reported by t6.8.1.2 #2, unchanged bob-plugins b3d5b357 synthetic editor updates fit CPU budgets failed at 13.30 ms typing CPU versus its 13 ms budget (Node v20.19.2, athena, load 3.1/3.5/3.8), then passed 9/9 in an isolated unchanged-tree rerun. This is a flake, not an areas regression. The budget came from b39442f3 / your phase bob-cli-s9.15.1.8. Evidence file:explicit:8692290c986564b1113c0afc. Active-epic routing via /sase_new_task; no separate task created.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.land/README.md) | [bob-cli-s9.15.1](bob-cli-s9.15.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.4][1] | Need epic scope for task-marks phase | 1 |
| read-by | [agent:bob-cli-s9.15.1.5][2] | Need the epic decisions and notes that govern this phase | 1 |
| read-by | [agent:bob-cli-s9.15.1.7][3] | parent epic scope | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.land--2][4] | Check parent phase scope and closeout conditions | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.land--4][4] | Need the parent phase acceptance scope and close criteria | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.7/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md

<!-- sase:referenced-by:end -->
