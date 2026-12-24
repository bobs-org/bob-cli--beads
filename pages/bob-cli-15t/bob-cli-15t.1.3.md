# Bead: bob-cli-15t.1.3 — Give REVIEW rows their look and fit the badge row

[Bead Pages](../README.md) / [bob-cli-15t.1](bob-cli-15t.1.md) / bob-cli-15t.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-15t.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-15t.plan.md) · **Assignee:** `bob-cli-15t.1.3` · **Size:** medium
**Created:** 2026-12-24 11:17:32 EST · **Closed:** 2026-12-24 15:17:43 EST
**Plan:** [202612/needs\_review\_lane\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/needs_review_lane_1.md)

## Description

review_rows: paint blue rows with an eye checkbox in Live Preview, Reading view, and Tasks lists, and fit five badges on one line, checked by screenshots.

## Notes

[2026-12-24T20:16:45Z · bob-cli-15t.1.3] PROPOSED FOLLOW-UP: known flakes and limits seen again on apollo, all outside this phase and mostly tracked — (1) bob-cli-w5: "synthetic editor updates fit CPU budgets" failed 4 of 5 runs here and 0 of 3 on clean 858d5ba2, where the best cursor time was 6.30 to 6.42 ms against a 6.5 ms limit; that workload does not load the new REVIEW row extension. Under load, "ANSWERED pills" and "task TODO marks" (0.25 ms limits), the expanded cursor+scroll ceiling, and the api.taskLinks budgets (50 ms session open, 12 ms keystroke p95) also missed once each. (2) bob-cli-141: docs-check gave up after 10 minutes of waiting for the compile slot; setting BOB_BIN to an already built bob lets every gate run. (3) bob-cli-10f: the task-tags parity test hit its 300 s cargo limit for the same reason; its fixture equals the output of the installed bob 0.10.0+247.

[2026-12-24T20:17:13Z · bob-cli-15t.1.3] HANDOFF: bob-ledger-tools 1.211.0 is deployed to the vault. Code: src/180d-plugin-review-rows.js tags rows with data-bob-review; styles.css has the look; reviewLaneWaitingLinks() in 180c gives waiting agents by note path. Real Obsidian does run on athena: npm run test:e2e:review-rows -- --out DIR (about 25 s) checks the rows in every view and the badge row, and saves light and dark screenshots. NOT CHECKED on the Mac itself: the one-line badge row was checked on Linux at the zoom and width measured from the request screenshot, with letter spacing added to match macOS text widths. There all five badges use about 606 of 636 px. Before the trim they would have used about 637.

[2026-12-24T20:17:43Z · bob-cli-15t.1.3] REVIEW rows are blue with an eye checkbox in Live Preview, Reading view, and Tasks lists, and TODAY, REVIEW, PENDING, NEXT, READY fit one line. bob-ledger-tools 1.211.0 is deployed with bob plugins sync (no force; vault bytes match the build). Verified on bob-plugins b5b60dc4 plus this change: validate 15/15; unit suite 0 failures, with the cargo-bound task-tags parity test (bob-cli-10f) checked against the installed bob instead; docs:check passes every gate using a prebuilt BOB_BIN. 12 new unit tests; removing any of nine behaviors makes one fail. Before merging b5b60dc4 (navigation only), a real Obsidian on athena passed all 12 checks in light and dark: each view, nested children, a return and a redo, the active line, an unsaved edit, agent chips off, the badge row, and unload. I looked at the screenshots. The perf suite is not green: the last run failed 3 of 66 CPU budgets at load 17 on 16 cores (bob-cli-w5 and neighbors, see note). The new extension itself costs about 0.55 ms of a 60 ms operation. The badge row was not checked on the Mac itself.

## Dependencies

- **Depends on:** [bob-cli-15t.1.2](bob-cli-15t.1.2.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [bob-cli-15t.1.5](bob-cli-15t.1.5.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-15t.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.3/README.md) | [bob-cli-15t.1.3](bob-cli-15t.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@b16f41f`](https://github.com/bobs-org/bob-plugins/commit/b16f41f866f75202241792f8a96f4c3cdf29f687) | feat(ledger-tools): paint REVIEW rows blue and fit five badges on a line | [bob-cli-15t.1.3](bob-cli-15t.1.3.md) | 2026-12-24 15:18:37 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15t.1.3][1] | Confirm the close | 4 |
| read-by | [agent:bob-cli-15t.1.5][2] | Need notes and outcome of the earlier phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.5/README.md

<!-- sase:referenced-by:end -->
