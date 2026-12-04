# Bead: bob-cli-s9.15.1 — Bound Bob plugin work during editing

[Bead Pages](../README.md) / [bob-cli-s9.15](bob-cli-s9.15.md) / bob-cli-s9.15.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.md) · **Assignee:** `bob-cli-s9.15.1.land`
**Created:** 2026-12-01 16:52:05 EST · **Closed:** 2026-12-03 21:59:24 EST
**Plan:** [202612/plugin\_editor\_hot\_path.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_editor_hot_path.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/plugin_editor_hot_path.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:43c3dd82994a7a24d62e0cd8 | attached via sase artifact create --bead |
| related | file:explicit:8692290c986564b1113c0afc | attached via sase artifact create --bead |
| related | file:explicit:876e54b6a10120680a643d16 | attached via sase artifact create --bead |

_Plus 14 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_editor_hot_path.md

<!-- sase:links:end -->

## Description

Bob editor updates reuse document facts, render visible marks incrementally, and meet tighter measured CPU budgets without changing appearance or behavior.

## Notes

[2026-12-01T23:23:58Z · bob-cli-sq.land] DISCOVERED ISSUE (from bob-cli-sq landing, 2026-12-01; for phase bob-cli-s9.15.1.3 task-structure and bob-cli-s9.15.1.8 editor-acceptance): bob-cli-sq did NOT supply task-anatomy CPU-gate coverage, so task-structure must add it as its plan says. On bob-plugins e1922019, scripts/test-editor-update-cpu-performance.cjs LEDGER_HOTSPOTS and buildWorkload() still omit createTaskAnatomyMarkExtension / setupTaskAnatomyMarks(), and the fixture has no task-block log/link/wire rows (bob-cli-sq epic note #1). The sq lander deliberately did not add it to the legacy LEDGER_HOTSPOTS workload because this epic requires the legacy subset to stay comparable; add it to the expanded workload. Two more sq phase proposals are already in this epic's scope: (a) bob-cli-sq.6 note #3 — taskAnatomyForestForDoc in bob-ledger-tools 264-plugin-task-anatomy-model.js calls doc.toString() and compares the whole source on every call even for a cached CM6 Text (marks layer now caches per doc version via taskAnatomyMarkModelForDoc; other forest callers still pay it) = task-structure's 'avoid anatomy's pre-cache doc.toString()'. (b) bob-cli-sq.2 note #2, sq.5 note #1, sq.6 note #4 — the 14 ms synthetic cursor budget failed on clean HEADs 4518975a/b3c3bfc3 (best 14.27–16.4 ms under load avg ~9.7) independent of sq changes = editor-acceptance's budget calibration.

[2026-12-02T04:59:44Z · bob-cli-s9.16.1.land] DISCOVERED ISSUE (from bob-cli-s9.16.1 landing; proposed by bob-cli-s9.16.1.1 note #2, bob-cli-s9.16.1.2 notes #1-2, bob-cli-s9.16.1.3 notes #1-2): 33b4bfe1 (phase bob-cli-s9.15.1.1) added package-lock.json and the devDependencies codemirror/state and codemirror/view (npm scope @codemirror). Any bob-plugins checkout without a fresh npm ci (including SASE linked checkouts, which have no node_modules at all) fails npm test with 'Cannot find module' for codemirror/state in scripts/test-editor-update-cpu-performance.cjs (test:perf) and scripts/test-ledger-tools-daily-context-incremental.cjs (unit). Reproduced by the s9.16.1 land agent on bob-plugins 7f8543e7 in a linked checkout with no node_modules: node --test scripts/test-ledger-tools-daily-context-incremental.cjs fails with that error. Three s9.16.1 phases misreported this as a pre-existing clean-base failure. Suggested remediation: a test preflight that names npm ci when node_modules is missing or older than package-lock.json, and document npm ci in AGENTS.md and docs/develop/validation.md. No new task created.

[2026-12-03T11:19:29Z · bob-cli-t6.8.1.land] DISCOVERED ISSUE from bob-cli-t6.8.1.land: after npm ci resolved missing CodeMirror dependencies reported by t6.8.1.2 #2, unchanged bob-plugins b3d5b357 synthetic editor updates fit CPU budgets failed at 13.30 ms typing CPU versus its 13 ms budget (Node v20.19.2, athena, load 3.1/3.5/3.8), then passed 9/9 in an isolated unchanged-tree rerun. This is a flake, not an areas regression. The budget came from b39442f3 / your phase bob-cli-s9.15.1.8. Evidence file:explicit:8692290c986564b1113c0afc. Active-epic routing via /sase_new_task; no separate task created.

[2026-12-03T20:25:42Z · bob-cli-s9.15.1.land] LAND AUDIT (bob-cli-s9.15.1.land, 2026-12-03): NOT READY TO CLOSE.

Reviewed this epic and its 3 notes, all 8 phases and every note, child epic bob-cli-s9.15.1.8.1 (and .8.1.5) landing notes, the plan's binding decisions, the decisions roster (no decision governs CPU gates or the test runtime), source fragments 015a/015b/265b/264/268/bob-chips 049/052, and the 24 epic commits 33b4bfe1..e8ec152d. bob-plugins e8ec152d and bob-cli 768d7412 match origin. Post-start drift since the child lander's 3eb3e17e audit (bob-cli d127f550 records stamp writer, dad91329 Gap Notes follow-core, 768d7412 ref callouts) is CLI-only. It neither duplicates nor alters the editor pipeline, so it needs no editor integration edit. bob-plugins has no non-epic commit after 62a19581. Real-Obsidian parity (27/27 x2), surface verdicts, matched matrix, deploy and smoke stand as recorded on bob-cli-s9.15.1.8. epic-symbols: none for this epic or parent phase bob-cli-s9.15.

REMAINING EPIC WORK (evidence file:explicit:876e54b6a10120680a643d16):
(1) Legacy typing regression. On an identical harness, HEAD typing best is about 20-25% above pre-epic 52934af1: Node 22 about 9.2 to 11.7 ms, Node 20 about 11.7 to 13.9 ms. Cursor improved about 40%. Bisect points at 4a257f62 (daily-context) and 22c3cf62 (task-structure). Providers: ledger-type 0.5 to 1.8 ms/op, because dailyContextDocState materializes all line facts plus a full-text join and ledgerTypeMarkCachedLinks rescans the whole note per keystroke. Task reqs 2.7 to 3.5 ms/op, because taskReqForest rebuilds per in-line edit. The acceptance calibration missed it because the baseline ran on Node 20 and the calibration on Node 22.
(2) Legacy timed loop coverage. Since 22c3cf62, timedViewPlugins is filtered before settleChips(), so chips:livePreview is no longer timed in the historical loops.
(3) The 13/4.5 ms legacy and 47/28/1.5/27 ms expanded ceilings were calibrated on Node 22.14.0 only. They fail deterministically on athena's system Node 20.19.2 (typing 13.2-14.2 ms; expanded cursor+scroll 28.47 ms). This is the root cause of epic note #3's flake.
(4) Epic note #2. The CodeMirror devDependencies added by 33b4bfe1 still have no npm ci preflight and no AGENTS.md or validation.md mention. A fresh checkout fails with MODULE_NOT_FOUND; this lander reproduced the missing node_modules state.
(5) b39442f3 raised the bob-ledger-tools bundle ceiling (8,752,094 to 9,213,842) without splitting epic growth from concurrent growth, as the plan required.
A medium tale finishes these and closes the epic.

[2026-12-03T20:26:00Z · bob-cli-s9.15.1.land] FOLLOW-UP TRIAGE COMPLETE (bob-cli-s9.15.1.land; /sase_new_task searches, a one-week flake sweep, and active-epic review):
- .1 #3 (14 ms gate overage), .3 #3 (load-sensitive gate), epic note #1(b) (14 ms cursor calibration), and epic note #3 (13.30 vs 13 ms flake from bob-cli-t6.8.1.land): epic-caused. They are folded into remaining-work items (1) and (3) of the land audit. No separate task.
- Epic note #2 (CodeMirror npm ci preflight and docs): epic-caused (33b4bfe1). It is remaining-work item (4), not a backlog task.
- .5 #1, block-id-prompt taskLinks API p95 13.30 vs 12 ms: duplicate of existing flake bob-cli-pg. The epic never touched block-id-prompt. This lander's reruns passed 4/4 twice, so a note was added instead of a +1. The editor-gate half is item (3).
- .1 #2, task-link warm-viewport CPU guard failing once in the full suite: same node as bob-cli-rh. Attributed evidence was added as a note, with no +1 and no new task.
- .2 #1 (291h/291e ownership): resolved. The inventory assigns 291h to task-marks and 291e to daily-context/link-marks; both are migrated, and createSnoozeWokenPillExtension (expanded) and createEventLinkTimesExtension (historical) are covered. Declined.
- .3 #2 (drawer and anatomy in the timed loop): resolved by the expanded workload, which times every registered ViewPlugin, drawer and anatomy included, under separate ceilings while the legacy loop stays comparable. Declined. Restoring chips is a separate epic item (2).
- .8 #1 (successor-wiring 3/59): resolved per .8 note #3. Declined.
- Epic note #1(a) (anatomy toString and coverage): resolved by 22c3cf62. Anatomy skips toString on a cache hit, and the gate covers anatomy 5+1. Declined.
- bob-cli-s9.15.1.8 note #5 dispositions (bob-cli-tw, tx, ty, l8 +1, and retained m6/m7/t7/t8/t9/gi/ta/tb/tc/qs/qr/np/td/ov/tl/rs/t6/tf) carry forward unchanged. Not refiled.

[2026-12-04T02:57:32Z · bob-cli-s9.15.1.land--b] FINAL DISPOSITIONS (bob-cli-s9.15.1 landing):
1. Legacy typing regression — resolved by the daily-context and task-requirement changes; the accepted legacy CPU gates pass.
2. Legacy timed loop — restored with chips:livePreview included in timed workloads.
3. Cross-runtime calibration — all six requested gates were calibrated and accepted across Node 20 and Node 22.
4. CodeMirror setup — npm ci preflight and setup documentation are present.
5. Bundle growth and inventory — ledger-tools growth since the A/B build is attributed (+69,504 bytes for Track Card and +1,660 bytes from other intervening editor updates); the final bundle is 9,128,196 bytes, 85,646 below its 9,213,842-byte ceiling. After the no-force sync, all five deployed main.js sizes and SHA-256 values match the final inventory in docs/develop/editor-performance.md.

Final verification: fresh cargo build --locked --bin bob succeeded; documented dry-run and real sync used --repo "$PWD" --no-pull without force; monitor tp44tfqtn6tg reported exit 0. The deployed startup smoke report at /tmp/bob-cli-editor-deployed-smoke.json passes with no failures, layout ready in 896 ms, 52,784,200-byte peak heap, no runtime errors, and all four editor probes opening the expected paths and modes. The docs:check gate also passed with 449 tests passed and 1 expected font-generation skip.

[2026-12-04T02:59:24Z · bob-cli-s9.15.1.land--b] Completed all eight child phases; appended the five final dispositions; the plan is marked done and validates; docs:check, fresh build, no-force sync, five deployed bundle comparisons, and deployed startup smoke passed. epic-symbols returned no rows.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.land.md) | [bob-cli-s9.15.1](bob-cli-s9.15.1.md) | 10 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@86b12ac`](https://github.com/bobs-org/bob-plugins/commit/86b12ac3eef5112842200d68a1b4a90f058f057a) | perf(editor): optimize daily editor update hot paths | [bob-cli-s9.15.1](bob-cli-s9.15.1.md) | 2026-12-03 16:13:26 EST |
| bob-plugins | [`bob-plugins@b283632`](https://github.com/bobs-org/bob-plugins/commit/b2836326c43b2333204e43f54bfa0e2b66b089a2) | perf(editor): avoid proxy scans in calendar updates | [bob-cli-s9.15.1](bob-cli-s9.15.1.md) | 2026-12-03 18:21:37 EST |
| bob-plugins | [`bob-plugins@4700a4d`](https://github.com/bobs-org/bob-plugins/commit/4700a4dc64e8f4031a558213440555175f0e46bf) | perf(editor): reuse unchanged calendar event rows | [bob-cli-s9.15.1](bob-cli-s9.15.1.md) | 2026-12-03 18:50:49 EST |
| bob-plugins | [`bob-plugins@d8f1797`](https://github.com/bobs-org/bob-plugins/commit/d8f17974fae271e9b055e9e29707125b33c1e08f) | perf(plugins): recalibrate editor CPU gate ceilings | [bob-cli-s9.15.1](bob-cli-s9.15.1.md) | 2026-12-03 19:39:03 EST |
| bob-plugins | [`bob-plugins@0dd1fe9`](https://github.com/bobs-org/bob-plugins/commit/0dd1fe9a15474e6d7b1d2866c6b5f5e4120e260b) | perf(editor): recalibrate editor CPU budgets across runtimes | [bob-cli-s9.15.1](bob-cli-s9.15.1.md) | 2026-12-03 20:13:21 EST |
| bob-plugins | [`bob-plugins@9fb275c`](https://github.com/bobs-org/bob-plugins/commit/9fb275cb7baf0920752bc123dd73afc1415fb0f3) | fix(editor): preserve fallback rows for lightweight documents | [bob-cli-s9.15.1](bob-cli-s9.15.1.md) | 2026-12-03 20:40:33 EST |
| bob-plugins | [`bob-plugins@7cec2b9`](https://github.com/bobs-org/bob-plugins/commit/7cec2b948e57ea22c9fb899f0e4c9b5f6f7121d2) | fix(editor): preserve incremental daily context updates | [bob-cli-s9.15.1](bob-cli-s9.15.1.md) | 2026-12-03 20:55:52 EST |
| bob-plugins | [`bob-plugins@a94ea87`](https://github.com/bobs-org/bob-plugins/commit/a94ea879e01a8a31aaff58c7f3dd053c4ab3a4ba) | fix(editor): repair daily context and editor validation docs | [bob-cli-s9.15.1](bob-cli-s9.15.1.md) | 2026-12-03 21:08:32 EST |
| bob-plugins | [`bob-plugins@83d2533`](https://github.com/bobs-org/bob-plugins/commit/83d253308e769c20f1dba9d026b2b17ca3b8f7db) | docs(perf): record final editor bundle inventory | [bob-cli-s9.15.1](bob-cli-s9.15.1.md) | 2026-12-03 21:32:51 EST |
| bob-cli--plans | [`bob-cli--plans@551442e`](https://github.com/bobs-org/bob-cli--plans/commit/551442e07df472903bc6311d07655f257ea89cfd) | docs(plan): mark editor hot path plan complete | [bob-cli-s9.15.1](bob-cli-s9.15.1.md) | 2026-12-03 22:01:25 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.4][1] | Need epic scope for task-marks phase | 1 |
| read-by | [agent:bob-cli-s9.15.1.5][2] | Need the epic decisions and notes that govern this phase | 1 |
| read-by | [agent:bob-cli-s9.15.1.7][3] | parent epic scope | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.5.land][4] | Confirm the containing epic remains with its waiting land agent | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.land--2][5] | Check parent phase scope and closeout conditions | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.land--4][5] | Need the parent phase acceptance scope and close criteria | 1 |
| read-by | [agent:bob-cli-s9.15.1.land--2][6] | Need current landing scope, follow-ups, and status before completing approved work | 1 |
| read-by | [agent:bob-cli-s9.15.1.land--3][6] | Continue the editor CPU landing from its open epic scope | 1 |
| read-by | [agent:bob-cli-s9.15.1.land--4][6] | Resume child epic landing checklist and verify current state | 1 |
| read-by | [agent:bob-cli-s9.15.1.land--5][6] | Read epic scope and its five follow-up dispositions before completing verification and closeout | 3 |
| read-by | [agent:bob-cli-s9.15.1.land--7][6] | Continue the requested editor hot path phase and verify its closeout requirements | 1 |
| read-by | [agent:bob-cli-s9.15.1.land--8][6] | Need phase scope, acceptance criteria, and five follow-up dispositions before closing the editor CPU phase | 1 |
| read-by | [agent:bob-cli-s9.15.1.land--9][6] | Need completion scope and follow-up dispositions for the editor hot-path phase | 1 |
| read-by | [agent:bob-cli-s9.15.1.land--b][6] | Confirm final phase status and required disposition notes before closeout | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.7/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.land.md

<!-- sase:referenced-by:end -->
