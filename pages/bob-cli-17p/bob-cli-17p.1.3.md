# Bead: bob-cli-17p.1.3 — Recheck bank data quietly

[Bead Pages](../README.md) / [bob-cli-17p.1](bob-cli-17p.1.md) / bob-cli-17p.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-17p.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-17p.plan.md) · **Assignee:** `bob-cli-17p.1.3` · **Size:** small
**Created:** 2026-12-26 08:05:01 EST · **Closed:** 2026-12-26 11:05:29 EST
**Plan:** [202612/review\_walk\_landing\_speed\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/review_walk_landing_speed_1.md)

## Description

quiet-bank: apply the same refetch, compare, and notify rules to the bank data service and its badges, cards, and period panels.

## Notes

[2026-12-26T16:04:30Z · bob-cli-17p.1.3] HANDOFF for landing-proof: bob-ledger-tools 1.221.0 gives the bank data service the quiet-reports rules. A switch reads a shown bank command only when it is behind a write, failed, or 5 min old. Vault events and the day rollover call apiBankInvalidate(reason, {passive: true}) and tell no mount; a direct call after a flag, acknowledge or config write still tells every mount at once. Passive reads and their news wait on api.landingHold through the lanes bank-report-fetch, bank-report-notify and bank-note-facts. Badges, cards, period panels and the footer read outdated/checking. The footer meter is now a mount of {command: "list"} while family b shows, so it counts as a shown command when you count bob processes. The Setup card header also moved to outdated/checking; the config write path (248l) still reads stale, which is how I read the plan. Not yet tried in real Obsidian.

[2026-12-26T16:04:43Z · bob-cli-17p.1.3] PROPOSED FOLLOW-UP: bob-cli docs-check counts time spent in the host compile queue against its 10-minute cargo build limit. On apollo the build waited 9+ minutes for a slot and docs-check failed with "cargo build --locked --bin bob timed out after 10 minutes"; it passed once the same binary was prebuilt. Same cause as bob-cli-10f (task-tags parity test, 300 s limit), which I also hit once and which passed after a prebuild.

[2026-12-26T16:04:55Z · bob-cli-17p.1.3] PROPOSED FOLLOW-UP: bob-cli-12u is still real after this phase: 241p-plugin-bank-marks.js reads state.report, but a bank mount sends state.results[key].report, so bankMarkReport and bankMarkReports are never filled. Its tests hide this by stubbing { report }. No new bead needed.

[2026-12-26T16:05:10Z · bob-cli-17p.1.3] PROPOSED FOLLOW-UP: the synthetic editor CPU limits in test-editor-update-cpu-performance.cjs miss on a clean base on apollo (tracked by bob-cli-w5). Alternating runs, base f89dabd1 vs this phase: cursor 7.15 vs 6.64 ms, typing 13.22 vs 13.16 ms. No new bead needed.

[2026-12-26T16:05:29Z · bob-cli-17p.1.3] Verified on bob-plugins f89dabd1 plus this change (bob-ledger-tools 1.221.0): test:unit 14,894 tests, 14,885 pass, 9 skipped, 0 fail; validate 15/15; docs:check all gates pass; bob plugins sync succeeded without -F. New tests cover no bob process on an unchanged switch, one refetch for an aged report, no repaint on identical output, only the mounts that show a changed command being told, and an immediate update after a flag or acknowledge. test:perf: 63 of 66 pass. Rerunning the two failing files twice each on a clean base and on this change gave one miss per run on both trees, the same synthetic editor CPU limit (bob-cli-w5) with matching times; the other two misses did not recur. Not tried in real Obsidian.

## Dependencies

- **Depends on:** [bob-cli-17p.1.2](bob-cli-17p.1.2.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [bob-cli-17p.1.5](bob-cli-17p.1.5.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-17p.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.3/README.md) | [bob-cli-17p.1.3](bob-cli-17p.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@9166f61`](https://github.com/bobs-org/bob-plugins/commit/9166f61844b6e54e86ace4ec55e0b038f36cbbec) | feat(ledger-tools): recheck bank data only when it is out of date | [bob-cli-17p.1.3](bob-cli-17p.1.3.md) | 2026-12-26 11:06:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-17p.1.3][1] | Check for new notes before recording results and closing | 3 |
| read-by | [agent:bob-cli-17p.1.4][2] | Check status and handoffs for cheap-repaints | 1 |
| read-by | [agent:bob-cli-17p.1.5][3] | Need sibling phase results before proving the landing speed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.5/README.md

<!-- sase:referenced-by:end -->
