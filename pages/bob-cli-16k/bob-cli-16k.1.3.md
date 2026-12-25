# Bead: bob-cli-16k.1.3 — Navigation Hotkeys understands REVIEW rows

[Bead Pages](../README.md) / [bob-cli-16k.1](bob-cli-16k.1.md) / bob-cli-16k.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16k--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-16k.md) · **Assignee:** `bob-cli-16k.1.3` · **Size:** small
**Created:** 2026-12-25 08:28:30 EST · **Closed:** 2026-12-25 10:39:54 EST
**Plan:** [202612/better\_review\_lane.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/better_review_lane.md)

## Description

walk_nav: teach the walk keys, group jumps, notices, and selector color about in_review rows before Ledger Tools produces them.

## Notes

[2026-12-25T15:39:37Z · bob-cli-16k.1.3] HANDOFF for walk_ledger (bob-cli-16k.1.5): Navigation Hotkeys 2.131.0 reads these fields on a REVIEW queue row. tier "in_review", tierLabel "REVIEW", baseTier "pending" (every key answers as in PENDING). agent = { note, name, group, since }, the same shape as bob freshness schema 18 (note is the vault path with .md; group is needs_you, failed, or review). linkCh is top level on the row: the UTF-16 column from agentWalkWaitingAgent, 0 for the first agent link. ]s lands there; if the live line changed it finds the link again from agent.note, and if the link is gone it lands at column 0, because the task is still due. Notices use reviewEntryView; the fallback says "name · to review · 2h 5m" plus the PENDING hint. setAttention("s", { tier: "in_review", ... }) paints blue. The nav docs page is at 5998 of its 6000-word cap. The test "s dot hues match the review footer tier hues" can gain in_review once Ledger Tools has its CSS rule.

[2026-12-25T15:39:45Z · bob-cli-16k.1.3] Unrelated failures seen on apollo, both already tracked and both reproduced on clean 617a6d8d: bob-cli-12q (task-status-cycler "a pane that opens before the vault write" fails under load, 7 of 28 loaded runs on base) and bob-cli-w5 (synthetic editor CPU budget, 3 of 3 on base and 2 of 3 here; "task TODO marks cost one text check" also failed 2 of 3 on base). The three-reserved tags fixture timed out once on a cold cargo build and passed once warm.

[2026-12-25T15:39:54Z · bob-cli-16k.1.3] Navigation Hotkeys 2.131.0 knows in_review: tier recognition, [S/]S ring between PROJECTS and PENDING, commitment counts, REVIEW notices and fallback, blue selector s, and landing in the winning agent's link. Verified: 15 new tests compare Alt+F, Ctrl+Alt+F, Alt+N (on and off landing), Ctrl+Enter, Alt+P and the decay card with PENDING, and cover the last PRE landing, the journal tier, emoji plus two agent links in the same and another note, and rows from an older Ledger Tools. npm run validate and docs:check pass; the selector preview passes its light and dark contrast checks. npm test: unit passed except one cold-cargo timeout (passes warm) and flake bob-cli-12q; perf passed except bob-cli-w5; both flakes reproduce on the clean base. bob plugins sync deployed it to the vault on apollo. Not run: the real Obsidian smoke test, because apollo has no Obsidian or Xvfb (only its offline self-test passed). No memory notes edited.

## Dependencies

- **Depends on:** [bob-cli-16k.1.2](bob-cli-16k.1.2.md) ✓ · ⧖ 2026-12-25
- **Blocks:** [bob-cli-16k.1.5](bob-cli-16k.1.5.md) ✓ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-16k.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.3/README.md) | [bob-cli-16k.1.3](bob-cli-16k.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@84fcf1c`](https://github.com/bobs-org/bob-plugins/commit/84fcf1c7a1e9f78127c8c3f1e7738e6fc7c635bd) | feat(nav): walk returned tasks in a REVIEW group | [bob-cli-16k.1.3](bob-cli-16k.1.3.md) | 2026-12-25 10:40:51 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16k.1.3][1] | Confirm the close landed | 2 |
| read-by | [agent:bob-cli-16k.1.5][2] | Notes from upstream phases for walk_ledger | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.5/README.md

<!-- sase:referenced-by:end -->
