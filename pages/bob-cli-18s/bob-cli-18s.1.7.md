# Bead: bob-cli-18s.1.7 — Making chips, docs, and a look review

[Bead Pages](../README.md) / [bob-cli-18s.1](bob-cli-18s.1.md) / bob-cli-18s.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-18s.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-18s.plan.md) · **Assignee:** `bob-cli-18s.1.7` · **Size:** medium
**Created:** 2026-12-27 09:11:44 EST · **Closed:** 2026-12-27 19:16:22 EST
**Plan:** [202612/task\_templates\_and\_task\_chips\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_templates_and_task_chips_1.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:48628026b12f418d4df1084c | attached via sase artifact create --bead |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

author: teach the make-or-edit card to write task chips, finish the docs, and review every chip state in real Obsidian in both themes.

## Notes

[2026-12-27T23:42:17Z · bob-cli-18s.1.7] PROPOSED FOLLOW-UP: Keep the ledger fallback test timeout tracked under bob-cli-10f — scripts/test-ledger-tools-task-tags.cjs:180 hit spawnSync cargo ETIMEDOUT after 300s on both the changed checkout and clean bob-plugins eb5705d0 during the CLI build.

[2026-12-27T23:42:42Z · bob-cli-18s.1.7] PROPOSED FOLLOW-UP: Track editor timing variability with bob-cli-w5 — scripts/test-editor-update-cpu-performance.cjs missed cursor at 6.88 ms on clean eb5705d0 and 6.89 ms on this tree (6.5 ms budget). The full suite missed typing at 12.95 ms, and one expanded selection run took 3.60 ms. Both editor tests passed on unchanged retry (typing 11.01 ms, cursor 6.19 ms).

[2026-12-27T23:42:50Z · bob-cli-18s.1.7] PROPOSED FOLLOW-UP: Wait for the active file to settle in the Obsidian task-chip navigation test — the first open after following the link showed home.md instead of dev.md once. The same suite passed on an unchanged retry.

[2026-12-27T23:44:23Z · bob-cli-18s.1.7] PROPOSED FOLLOW-UP: Make the synthetic editor harness initialize the template store — scripts/test-editor-update-cpu-performance.cjs:53 returns undefined from addCommand, so templateSetup logs a command.id TypeError on clean eb5705d0 and this branch. Real Obsidian and the dedicated chip tests do initialize the store.

[2026-12-28T00:02:15Z · bob-cli-18s.1.7] PROPOSED FOLLOW-UP: Keep the stale agent tag fixture with bob-cli-18x — once the Cargo lock cleared, scripts/test-ledger-tools-task-tags.cjs:180 failed identically on clean bob-plugins eb5705d0 and the edited tree. Bob returns “Hand to a SASE agent · links it into today” while the fixture expects “Ask Bob to hand this task to a SASE agent”.

[2026-12-28T00:05:19Z · bob-cli-18s.1.7] PROPOSED FOLLOW-UP: Retain the existing performance flakes bob-cli-pg, bob-cli-w5 and bob-cli-vi — full npm test under load missed three taskLinks budgets, two editor tests and tree-index. All six also failed on clean eb5705d0 under load (taskLinks 57/14/21 ms, expanded typing 76.58 ms, synthetic typing 17.60 ms and tree build 38.82 ms). No budgets were changed.

[2026-12-28T00:16:22Z · bob-cli-18s.1.7] Deployed Bob Chips 0.19.0 via bob plugins sync and verified zero remaining copies. In real Obsidian, made, edited and converted Add chips, checked name/ID completion, missing-ID refusal and live task previews. Reviewed all states beside Copy and Run on ordinary and Blocked rows in both themes, attached six screenshots and improved contrast and loading. Updated both guides, the approved glossary entry and decision. Build, 15/15 manifests, 336 focused tests, author/template/task E2Es, deployed startup smoke, docs checks and sase tool run check passed (18,626 Rust tests). Full npm test hit the existing agent-tag fixture mismatch and six timings also reproduced on clean eb5705d0. Standalone perf passed 73/75 with taskLinks and synthetic typing still over budget. Follow-ups recorded, no epic symbols.

## References

- file:explicit:9021d01dcbaf3021dcde71dd
- file:explicit:736820684b22720890828a7f
- file:explicit:6ee72163a24d254939b66c6f
- file:explicit:5e8c5400e000a6bb85acb0ad
- file:explicit:3a6212c4ff2084ace6867685
- file:explicit:48628026b12f418d4df1084c

## Dependencies

- **Depends on:** [bob-cli-18s.1.6](bob-cli-18s.1.6.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-18s.1.8](bob-cli-18s.1.8.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-18s.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-18s.1.7/README.md) | [bob-cli-18s.1.7](bob-cli-18s.1.7.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`941629f`](https://github.com/bobs-org/bob-cli/commit/941629fe5d5279731de1b7570f7436a7a689dc3c) | docs(chips): record template IDs and shared command targeting | [bob-cli-18s.1.7](bob-cli-18s.1.7.md) | 2026-12-27 19:18:03 EST |
| bob-plugins | [`bob-plugins@be050e8`](https://github.com/bobs-org/bob-plugins/commit/be050e8f8625238ddbeb17fcc3b725edee4efb88) | feat(chips): choose and preview task templates in the chip editor | [bob-cli-18s.1.7](bob-cli-18s.1.7.md) | 2026-12-27 19:18:46 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-18s.1.7][1] | Confirm recorded baseline failures, six screenshot references and phase scope before the symbol check | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-18s.1.7/README.md

<!-- sase:referenced-by:end -->
