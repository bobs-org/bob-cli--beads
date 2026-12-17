# Bead: bob-cli-104.6 — Make same-note Task Split resolve its anchor instead of rolling back

[Bead Pages](../README.md) / [bob-cli-104](README.md) / bob-cli-104.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.61.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.61.plan.md) · **Assignee:** `bob-cli-104.6` · **Size:** small
**Created:** 2026-12-16 09:14:42 EST · **Closed:** 2026-12-16 14:27:15 EST
**Plan:** [202612/ranked\_beads\_fix\_train.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ranked_beads_fix_train.md)

## Description

same-note-split: strip the staged task line's line ending with taskSplitStripEnding in applyTaskSplitSameNote and add a full-gesture regression through a settled write (bob-cli-ye).

## Notes

[2026-12-16T19:26:50Z · bob-cli-104.6] bob-cli-ye: same-note Task Split now strips the staged line ending in applyTaskSplitSameNote (taskSplitStripEnding) before navTaskSettleLineBlockId and navResolveSettledTaskAnchor. persistTaskSplitPostimages already uses splitMarkdownContent.lines (endings stripped); no change there. Files: plugins/bob-navigation-hotkeys/src/653-plugin-task-split.js, rebuilt main.js, scripts/test-navigation-task-split-gesture.cjs. Failing-before (parent 89983f41, LF case): node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-navigation-task-split-gesture.cjs → "lf: Split task anchor could not be resolved; the split was rolled back". Passing-after: same command 26/26 pass (LF, CRLF, no-final-newline). npm run build:check, test:unit (12662 pass / 6 skip), test:perf (48/48), docs:inventory:check all green. Live Obsidian not reachable from this athena host; land agent owns the live check. Vault sync refused: bob-cli-106.5 (ws 11, still RUNNING) deployed an uncommitted bob-navigation-hotkeys build on e0a4ba5; did not pass -F. Land agent should bob plugins sync -p bob-navigation-hotkeys after this stitch lands. SHA is this turn's bob-plugins stitch.

[2026-12-16T19:27:03Z · bob-cli-104.6] PROPOSED FOLLOW-UP: bob-cli docs/develop/decisions.md generated drift — npm run docs:check (bob-plugins) and just docs-check (bob-cli fe96412 clean tree) both fail with "out of date: docs/develop/decisions.md (run just docs-gen)"; reproduces identically without this phase's files.

[2026-12-16T19:27:15Z · bob-cli-104.6] Same-note Task Split strips staged line endings before the settled-write anchor lookup (bob-cli-ye). Gesture regression failed on parent 89983f41 with the rollback notice and then passed for LF, CRLF, and no-final-newline; build:check, unit, and perf green. Did not close bob-cli-ye. Vault sync blocked by running bob-cli-106.5 uncommitted deploy; live Obsidian not reachable from athena.

## Dependencies

- **Depends on:** [bob-cli-104.5](bob-cli-104.5.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-104.7](bob-cli-104.7.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-104.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.6/README.md) | [bob-cli-104.6](bob-cli-104.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@1d551c9`](https://github.com/bobs-org/bob-plugins/commit/1d551c94ebdffd545d5e2cac9392934aba063b27) | fix(bob-navigation-hotkeys): resolve same-note Task Split after a settled write | [bob-cli-104.6](bob-cli-104.6.md) | 2026-12-16 14:28:20 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-104.6][1] | Need notes, remaining work, and whether earlier agent already landed this phase | 2 |
| read-by | [agent:bob-cli-104.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-104.land.md

<!-- sase:referenced-by:end -->
