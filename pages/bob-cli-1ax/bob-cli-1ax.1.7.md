# Bead: bob-cli-1ax.1.7 — Marks in the app's pickers

[Bead Pages](../README.md) / [bob-cli-1ax.1](bob-cli-1ax.1.md) / bob-cli-1ax.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1ax--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.md) · **Assignee:** `bob-cli-1ax.1.7` · **Size:** medium
**Created:** 2026-12-29 23:10:17 EST · **Closed:** 2026-12-30 17:39:30 EST
**Plan:** [202612/capture\_panel\_task\_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_task_marks.md)

## Description

mac_pickers: draw agent marks on picker rows and similar tasks, and keep agent names searchable.

## Notes

[2026-12-30T12:35:39Z · bob-cli-1aq.1.1] From bob-cli-1aq.1.1: task rows now carry an optional `agent_ids` (strings, best first, omitted when empty). It is on every `capture-complete` task candidate, on the task rows of `block_id.goto.rows`, on `move_choice` rows and on Pull-In rows. The contract is "Find a task by its agent" in docs/agents.md, with vectors in tests/fixtures/task_agent_ids/vectors.json. When `agent_ids` is present it supersedes this epic's low-priority label search; keep that only for older replies. A label never supplies IDs, and mark eligibility never filters them. Bob now has one cache of agent note facts, `agent-note-facts` (src/native/task_agent_ids.rs, docs/develop/vault-cache.md): extend it and bump its schema instead of adding a second. `dependency-task-facts` v4 caches each task line's agent link targets and aliases, before display cleanup. On an ID match the ID follows the robot and takes the place of `@machine`; without a live robot the app shows a plain robot and the ID. Commit: the one with `Bead: bob-cli-1aq.1.1` on bob-cli master.

[2026-12-30T18:13:16Z · bob-cli-1ax.1.7] Release A/B speed (CaptureCore -O on athena, 25 warm iterations across 3 rounds on real read-only vault payloads from bob 7e1173acd, baseline 2a588094 -> ours, p95): decode wikilink_open (746 rows, 53 marked, 362 KB) 24.2-25.7 -> 27.4-28.6 ms (+11%); decode wikilink_closed (6,595 rows, 0 marked, 3.51 MB) 243.1 -> 240.9 ms (-0.9%); index wikilink_open 54.1-57.8 -> 52.8-60.7 ms (flat); local filter per key well under 16 ms budget and within 20% gate — wikilink_open ("", "sase-281", "implementation", "apollo") 5.1-9.2 -> 5.2-8.9 ms, task_link (744 rows) 4.3-8.3 -> 4.7-8.0 ms, task_goto (744 rows) 4.3-8.6 -> 4.3-7.0 ms, task_complete (746 rows) 3.0-6.7 -> 3.2-6.0 ms; wikilink_closed (6,595 rows) 45.8-48.7 -> 48.2-50.2 ms (+3-5%, pre-existing >16 ms closed-list follow-up tracked on bob-cli-1aq.1.3 Note #2). Not measured: installed-app first paint (100 ms) and settled preview (150 ms) via Scripts/capture-perf-report, because agents may not run just install on hypnos.

[2026-12-30T18:13:25Z · bob-cli-1ax.1.7] PROPOSED FOLLOW-UP: Measure capture panel picker first paint (100 ms budget) and settled preview with Similar Tasks marks (150 ms budget) via Scripts/capture-perf-report after Bryan installs the build with picker task marks — agents may not run just install on hypnos (parallels bob-cli-1aq.1.3 Note #3).

[2026-12-30T22:39:17Z · bob-cli-1ax.1.7--5] PROPOSED FOLLOW-UP: Fix flaky BobMacCaptureTests.SimilarTasksActionsTests.testFocusingStaleRowFiresOneImmediateLaneCall in bobs-org/bob-mac-capture — failed once at SimilarTasksActionsTests.swift:258 (XCTAssertGreaterThanOrEqual 1 < 2 in 0.531s) on landed CI run 52841046594 attempt 1 at a219a1d1cd613c97e0724709d66b4fe6a546e37f, passed on pre-land run 52827732124 and on master run 52846122380 at direct child 0da1bdfd9542bd92aaa60972ece6c981ea8eb41e without touching SimilarTasksActionsTests or focusSimilarRow. Root cause: waitUntil { !model.similarTasks.pending || model.similarTasks.focusedRowID != nil } returns immediately because focusSimilarRow sets focusedRowID synchronously, leaving only a fixed 200ms sleep for fake-bob capture-related to acquire FAKE_BOB_RECORD_PATH.lock and write argv=capture-related while concurrent capture-parse/live-preview calls contend for it. Fix by polling recordURL inside waitUntil until the expected capture-related call is recorded.

[2026-12-30T22:39:30Z · bob-cli-1ax.1.7--5] Verified and landed bob-cli-1ax.1.7 (Marks in the app's pickers) in bobs-org/bob-mac-capture at commit a219a1d1cd613c97e0724709d66b4fe6a546e37f (rebased onto 84acdfee with CaptureClosedTaskMatchCounter/refreshPickerTaskMarks parity). Post-rebase local/portable/Mac scratch checks: just check-scripts (199/199), just docs-check (335 URLs / 0 lychee errors / 449 docs tests), just portable-check on athena (4,238 tests / 2 skipped / 0 failures + swift format lint clean), hypnos scratch bundle.sh + typecheck-tests.sh across all 4 test targets. Pre-land CI: run 52811296064 (initial) and run 52827732124 (post-fix green). Visual inspection of render-fixtures PNGs from 52827732124: Pull-In ID-match shows full sase#^running unclipped with single robot + dot pip + sase-281 replacing @apollo; narrow 320 pt picker drops @machine on robot marks while keeping @apollo on armed task; increased-contrast/rest/match/Similar Tasks light+dark PNGs show crisp contrast borders/inks, no duplicate robots, plain robot on logged-only/closed matches, and 34 pt picker / 22 pt Similar Tasks row heights. Landed CI: run 52841046594 on a219a1d1 (attempt 1 passed scripts, Build, Test 1/2, Lint Swift formatting, Bundle, Verify plist and signature, Launch smoke test, Install and reinstall, failing only on pre-existing flaky SimilarTasksActionsTests.testFocusingStaleRowFiresOneImmediateLaneCall; attempt 2 cancelled by GitHub hosted-runner miss after origin/master moved to direct child 0da1bdfd9542bd92aaa60972ece6c981ea8eb41e) and run 52846122380 on master tip 0da1bdfd9542bd92aaa60972ece6c981ea8eb41e (direct child of a219a1d1 preserving all picker/Similar Tasks changes) verified green via Scripts/macos-ci-check --landed 0da1bdfd9542bd92aaa60972ece6c981ea8eb41e (exit 0, monitor xcb8xkrpnyxc) across all required scripts and macos jobs/steps. CaptureCore release A/B benchmark summary (Note #2, CaptureCore -O on athena, p95): decode wikilink_open 24.2-25.7 -> 27.4-28.6 ms (+11%), decode wikilink_closed 243.1 -> 240.9 ms (-0.9%), index wikilink_open 54.1-57.8 -> 52.8-60.7 ms (flat), local filter per key well under 16 ms budget and within 20% gate across wikilink_open/task_link/task_goto/task_complete, wikilink_closed 45.8-48.7 -> 48.2-50.2 ms (+3-5%). Unverified items: installed-app Scripts/capture-perf-report first-paint (100 ms) and settled-preview (150 ms) budgets deferred in Note #3 because agents may not run just install on hypnos.

## Dependencies

- **Depends on:** [bob-cli-1ax.1.3](bob-cli-1ax.1.3.md) ✓ · ⧖ 2026-12-29
- **Depends on:** [bob-cli-1ax.1.4](bob-cli-1ax.1.4.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1ax.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.1.7.md) | [bob-cli-1ax.1.7](bob-cli-1ax.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@a219a1d`](https://github.com/bobs-org/bob-mac-capture/commit/a219a1d1cd613c97e0724709d66b4fe6a546e37f) | feat(pickers): draw Obsidian agent marks on picker and Similar Tasks rows | [bob-cli-1ax.1.7](bob-cli-1ax.1.7.md) | 2026-12-30 16:12:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1aq.1.1][1] | Check open state for note | 3 |
| read-by | [agent:bob-cli-1aq.1.3--1][2] | Check whether picker robot marks landed before landing agent search | 1 |
| read-by | [agent:bob-cli-1aq.1.land][3] | Check marks phase integration with agent_ids | 1 |
| read-by | [agent:bob-cli-1ax.1.7--2][4] | Review bead requirements and commit scope for bob-cli-1ax.1.7 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1aq.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1aq.1.3.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1aq.1.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.1.7.md

<!-- sase:referenced-by:end -->
