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

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_editor_hot_path.md

<!-- sase:links:end -->

## Description

Bob editor updates reuse document facts, render visible marks incrementally, and meet tighter measured CPU budgets without changing appearance or behavior.

## Notes

[2026-12-01T23:23:58Z · bob-cli-sq.land] DISCOVERED ISSUE (from bob-cli-sq landing, 2026-12-01; for phase bob-cli-s9.15.1.3 task-structure and bob-cli-s9.15.1.8 editor-acceptance): bob-cli-sq did NOT supply task-anatomy CPU-gate coverage, so task-structure must add it as its plan says. On bob-plugins e1922019, scripts/test-editor-update-cpu-performance.cjs LEDGER_HOTSPOTS and buildWorkload() still omit createTaskAnatomyMarkExtension / setupTaskAnatomyMarks(), and the fixture has no task-block log/link/wire rows (bob-cli-sq epic note #1). The sq lander deliberately did not add it to the legacy LEDGER_HOTSPOTS workload because this epic requires the legacy subset to stay comparable; add it to the expanded workload. Two more sq phase proposals are already in this epic's scope: (a) bob-cli-sq.6 note #3 — taskAnatomyForestForDoc in bob-ledger-tools 264-plugin-task-anatomy-model.js calls doc.toString() and compares the whole source on every call even for a cached CM6 Text (marks layer now caches per doc version via taskAnatomyMarkModelForDoc; other forest callers still pay it) = task-structure's 'avoid anatomy's pre-cache doc.toString()'. (b) bob-cli-sq.2 note #2, sq.5 note #1, sq.6 note #4 — the 14 ms synthetic cursor budget failed on clean HEADs 4518975a/b3c3bfc3 (best 14.27–16.4 ms under load avg ~9.7) independent of sq changes = editor-acceptance's budget calibration.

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

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.7/README.md

<!-- sase:referenced-by:end -->
