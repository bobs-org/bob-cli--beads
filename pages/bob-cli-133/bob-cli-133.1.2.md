# Bead: bob-cli-133.1.2 — Implement the shared completion contract in the Bob SASE plugin

[Bead Pages](../README.md) / [bob-cli-133.1](bob-cli-133.1.md) / bob-cli-133.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-133--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-133.md) · **Assignee:** `bob-cli-133.1.2` · **Size:** medium
**Created:** 2026-12-22 12:06:52 EST · **Closed:** 2026-12-22 12:50:20 EST
**Plan:** [202612/recipe\_completion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recipe_completion.md)

## Description

obsidian-engine: In bob-plugins, separate the completion session from requests and key ownership. Implement the shared fixture, stable popup, safe acceptance, startup and rebind handling, and opt-in server checks.

## Notes

[2026-12-22T17:50:05Z · bob-cli-133.1.2] PROPOSED FOLLOW-UP: Fix the stale role expectation in bob-plugins scripts/test-editor-update-cpu-performance.cjs:1712. "task-structure providers cache forests and update only dirty visible lines" fails on anatomyRoles.has("link") in 3 of 3 runs on a clean export of 52eab488 and still at 1ebd4395. Corroborates the notes on bob-cli-12d.1.2 and bob-cli-122, which trace it to d838d338. The bundle ceiling breach they name beside it is settled here: bob-sase is re-baselined at 111,655 bytes with a ceiling of 117,238.

[2026-12-22T17:50:11Z · bob-cli-133.1.2] Hand-off. MEASURED on athena, CPU per edit in a recipe: 1.81 to 2.23 ms before, 1.85 to 2.44 ms after, gate 12.5 ms. Held 1,700-row list: 2.15 to 2.53 ms with stand-in menu elements. Installed server: 2.7 s cold start, median completion 6.4 ms including sync. FOR obsidian-menu: scripts/obsidian-sase-e2e.cjs passes every stage here in 10 to 25 s, so the startup timeout from planning did not reproduce. Its steps now follow the silent bare # and cover a stable menu, Tab during a refresh and Return on finished text. The startup message uses class bob-sase-startup because Bob Snippets gives up Tab whenever it sees .bob-sase-completion. docs/bob-sase.md still describes the old triggers, keys and startup, since the plan gives that page to obsidian-menu. FOR acceptance: add BOB_SASE_FIXED_SERVER=1 to BOB_SASE_INTEGRATION=1 to assert the fixed-server rows, which otherwise only report. The installed server gives 0 of 10 macros after a directive value and 205 automatic rows for note: today. Fixture sha256 starts e5633d3e27153d32. SYNC: deployed with -p bob-sase only, because a full sync refuses over an unlanded bob-navigation-hotkeys build from dev_14, which was left alone.

[2026-12-22T17:50:20Z · bob-cli-133.1.2] Implemented the ten-rule contract in plugins/bob-sase and verified it on 1ebd4395 plus this change: 13,614 unit tests pass with 0 failures, validate and docs:check pass, both opt-in real-server tests pass, the real Obsidian e2e passes every stage, and 12 contended runs of the new suite had no flakes. test:perf passes 56 of 57; the one failure is identical on the clean base and noted as a proposed follow-up. bob-sase is synced to the vault and matches byte for byte.

## Dependencies

- **Blocks:** [bob-cli-133.1.3](bob-cli-133.1.3.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-133.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.2/README.md) | [bob-cli-133.1.2](bob-cli-133.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@88d01ee`](https://github.com/bobs-org/bob-plugins/commit/88d01ee4370c0e0cb658e1209cfefd155394a027) | feat(bob-sase): hold the recipe menu steady and accept only current edits | [bob-cli-133.1.2](bob-cli-133.1.2.md) | 2026-12-22 12:51:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-133.1.2][1] | Check which notes landed before retrying | 2 |
| read-by | [agent:bob-cli-133.1.3][2] | See what the previous phase landed | 1 |
| read-by | [agent:bob-cli-133.1.4][3] | Check whether the perf failure is already recorded | 1 |
| read-by | [agent:bob-cli-133.1.7][4] | Check sibling phase notes and landed work | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.7/README.md

<!-- sase:referenced-by:end -->
