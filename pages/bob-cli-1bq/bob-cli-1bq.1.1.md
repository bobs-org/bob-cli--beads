# Bead: bob-cli-1bq.1.1 — Measure big notes in real Obsidian

[Bead Pages](../README.md) / [bob-cli-1bq.1](bob-cli-1bq.1.md) / bob-cli-1bq.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.plan.md) · **Assignee:** `bob-cli-1bq.1.1` · **Size:** medium
**Created:** 2026-12-31 13:25:45 EST · **Closed:** 2026-12-31 15:24:37 EST
**Plan:** [202612/idea\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/idea_notes.md)

## Description

profile: in bob-plugins, add a big-note mode to the Obsidian profiler, record typing, saving and priority-roll times for sase and bob whole and split, and speed up the note-settle pass.

## Notes

[2026-12-31T20:08:09Z · bob-cli-1bq.1.1] Big-note numbers, real Obsidian 1.16.2 on athena, 2026-12-31, medians of 8 after 2 warmups, new build, whole -> split. sase (1261 lines, 80 parked -> 619 lines): typing key to screen 108 -> 78 ms, save key to written 3 -> 3 ms, save key to indexed 335 -> 257 ms, Alt+P key to screen 314 -> 245 ms. bob (1038 lines, 72 parked -> 436 lines): typing 95 -> 71 ms, save written 3 -> 3 ms, indexed 320 -> 257 ms, Alt+P 270 -> 228 ms. Settle + anatomy passes together (apollo, Node 24): sase 30.7 -> 15.4 ms, bob 23.5 -> 10.2 ms, equal output on 4,869 texts. Full tables: bob-plugins docs/develop/editor-performance.md, "Big notes, whole and split". Rerun with npm run profile:obsidian -- --big-note sase.md. no_gain does not apply: splitting is faster.

[2026-12-31T20:08:19Z · bob-cli-1bq.1.1] PROPOSED FOLLOW-UP: Alt+P sometimes freezes Obsidian for 6 to 17 s on a large note (bug, bob-navigation-hotkeys) — about 1 roll in 10 on whole sase and bob, on base dca065f1 too; worst split sample 4 s. A CPU profile of one 20 s sase freeze puts 17 s in mirrorMentionHandEdit -> relationMentionSourceOwnerLine -> findTaskLineByTrailingBlockId (src/080-dependency-identity.js:39), which calls isObsidianTaskAtLine(content, index) for every line, and each call re-splits and re-indexes the whole note. Likely fix: test getTrailingBlockId(line) === wanted first, or pass line contexts and lines computed once. The bob freeze was not profiled.

[2026-12-31T20:08:29Z · bob-cli-1bq.1.1] PROPOSED FOLLOW-UP: bob-plugins task-tags fallback fixture is out of date (ci) — scripts/test-ledger-tools-task-tags.cjs "the fallback fixture matches bob-cli output for the three-reserved config" fails on clean base dca065f1: bob-cli now describes #agent as "Hand to a SASE agent · links it into today", the fixture still says "Ask Bob to hand this task to a SASE agent". It hides behind a 300 s cargo timeout when bob-cli is not built yet.

[2026-12-31T20:24:22Z · bob-cli-1bq.1.1] PROPOSED FOLLOW-UP: flaky bob-plugins test under CPU load (flake) — scripts/test-task-status-cycler-today-links.cjs "a pane that opens before the vault write takes the edit itself" passes 12/12 alone, but fails 12 of 48 runs on clean 38186fa9 (10 of 48 with this phase) when eight copies run at once.

[2026-12-31T20:24:37Z · bob-cli-1bq.1.1] Added --big-note to the Obsidian profiler, recorded sase and bob whole and split on athena (docs/develop/editor-performance.md and the note on this bead), and halved the settle and anatomy passes with equal output on 4,869 texts against dca065f1 and 1,316 against 38186fa9; settle vectors pass. On merged 38186fa9: build check and docs:check pass; test:unit 15,867 pass, 2 fail, both also failing on the clean base (stale task-tags fixture, load flake). test:perf was run before the merge at load 11-24 on 16 CPUs, above its limit of 5: 5 budget failures, then 1 per round here against 4-5 on the base, so it has no clean pass. Plugins synced on apollo.

## Dependencies

- **Blocks:** [bob-cli-1bq.1.2](bob-cli-1bq.1.2.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1bq.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.1/README.md) | [bob-cli-1bq.1.1](bob-cli-1bq.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@42f138c`](https://github.com/bobs-org/bob-plugins/commit/42f138cd97e8b3b73795d6163e17b55355f2c9f6) | perf(ledger-tools): halve the settle pass and profile big notes | [bob-cli-1bq.1.1](bob-cli-1bq.1.1.md) | 2026-12-31 15:25:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1bq.1.1][1] | check for changes before closing | 3 |
| read-by | [agent:bob-cli-1bq.1.14][2] | See sibling phase notes before drilling | 1 |
| read-by | [agent:bob-cli-1bq.1.2][3] | Check what the prior phase landed and noted | 1 |
| read-by | [agent:bob-cli-1bq.1.land][4] | Need the child scope and notes | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.14/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.2/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.1.land.md

<!-- sase:referenced-by:end -->
