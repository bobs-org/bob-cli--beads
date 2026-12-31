# Bead: bob-cli-1ax.1.5 — Keep Obsidian, bob, and the app in step

[Bead Pages](../README.md) / [bob-cli-1ax.1](bob-cli-1ax.1.md) / bob-cli-1ax.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1ax--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.md) · **Assignee:** `bob-cli-1ax.1.5` · **Size:** small
**Created:** 2026-12-29 23:10:16 EST · **Closed:** 2026-12-30 04:53:17 EST
**Plan:** [202612/capture\_panel\_task\_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_task_marks.md)

## Description

parity: run bob's vectors through the Obsidian plugin, fail its tests when a new link mark is not in the catalog, and write the decision record if approved.

## Notes

[2026-12-30T07:44:14Z · bob-cli-1ax.1.5] PROPOSED FOLLOW-UP: bob-plugins npm test hit four pre-existing tracked failures unrelated to bob-cli-1ax.1.5 — (1) bob-cli-18x: scripts/test-ledger-tools-task-tags.cjs:180 clean-base #agent description mismatch against bob-cli 9567cb60e ("Hand to a SASE agent · links it into today" vs "Ask Bob to hand this task to a SASE agent"); (2) bob-cli-10f: same test hit 300s cargo ETIMEDOUT on cold compile during full test:unit; (3) bob-cli-12q: scripts/test-task-status-cycler-today-links.cjs:435 flaked once under full test:unit load, passed 24/24 on rerun; (4) bob-cli-w5: scripts/test-editor-update-cpu-performance.cjs:2286 hit typing 12.69 ms vs 12.5 ms budget under host load 6.2/9.8/9.9, passed 14/14 on rerun (11.89 ms typing, 6.45 ms cursor).

[2026-12-30T09:53:17Z · bob-cli-1ax.1.5--1] Completed parity phase across bob-plugins and bob-cli: copied catalog.json and vectors.json byte-for-byte into bob-plugins (verified with cmp), added scripts/test-ledger-tools-task-link-marks-parity.cjs covering all 76 vectors through live-doc and cross-note memo resolvers plus taskLinkAgentMarkModel, src/fragments.json daily Task Link widget discovery with unlisted-provider negative tests, and combined Live Preview + Reading draw order (7/7 pass), updated only the Mac entry under Deferred in bob-plugins/docs/agent-chips.md, recorded decisions:capture-leans-toward-obsidian-marks (regenerating AGENTS.md, CLAUDE.md, sase/memory/*, and docs/develop/decisions.md), synced plugins (bob plugins sync --no-pull). Verified: bob-plugins parity test 7/7, npm run validate 15/15, full npm test (pre-existing tracked issues recorded in note #1), BOB_CLI_DIR=$PWD npm run docs:check (all gates green, 449 docs unit tests), bob-docs lint, cargo fmt --all -- --check, just check-release-tools (148/148), and cargo clippy clean in monitor cvxwj3synsf0 (30m 27s) before cargo test hit the 1h timeout due solely to apollo-rustc-wrapper compile-slot/memory contention; zero Rust/Cargo/test/script files changed in bob-cli.

## Dependencies

- **Depends on:** [bob-cli-1ax.1.1](bob-cli-1ax.1.1.md) ✓ · ⧖ 2026-12-29
- **Blocks:** [bob-cli-1ax.1.8](bob-cli-1ax.1.8.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1ax.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.1.5.md) | [bob-cli-1ax.1.5](bob-cli-1ax.1.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f815557`](https://github.com/bobs-org/bob-cli/commit/f8155577232794dbfe501858e13bc3e1f981e738) | docs(memory): record that capture panel leans toward Obsidian's task marks | [bob-cli-1ax.1.5](bob-cli-1ax.1.5.md) | 2026-12-30 04:54:47 EST |
| bob-plugins | [`bob-plugins@61e1fd2`](https://github.com/bobs-org/bob-plugins/commit/61e1fd2aa8bb10c63e2579b7094e46a2ec086d5f) | test(ledger-tools): enforce task-link mark parity and widget catalog | [bob-cli-1ax.1.5](bob-cli-1ax.1.5.md) | 2026-12-30 04:55:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1ax.1.5--1][1] | Check bead state, notes, and scope after monitored just check timeout | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.1.5.md

<!-- sase:referenced-by:end -->
