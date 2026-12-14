# Bead: bob-cli-xs.7 — The album pill and the Beats cabinet on the Prose Card

[Bead Pages](../README.md) / [bob-cli-xs](README.md) / bob-cli-xs.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6k.plan.md) · **Assignee:** `bob-cli-xs.7` · **Size:** medium
**Created:** 2026-12-13 18:15:11 EST · **Closed:** 2026-12-13 21:04:03 EST
**Plan:** [202612/prose\_albums.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_albums.md)

## Description

beats_cabinet: paint the placed-count pill and a passive Beats cabinet on a bound Prose Card, from bob's computed plan only.

## Notes

[2026-12-14T02:03:26Z · bob-cli-xs.7] HANDOFF for beats_sheet (bob-cli-xs.10): define plugin.openBeatsSheet({path}) and the pill opens it and the cabinet header gains "Open sheet"; until then the pill opens the cabinet and no button shows. Reuse beatsBuildRow / beatsBuildPlan (241tm), the plan model beatsPlanForNote (241tl), and scripts/beats-harness.cjs with its real bob report fixture.

[2026-12-14T02:03:34Z · bob-cli-xs.7] HANDOFF for record_beats (bob-cli-xs.8): the stranded-folds sheet still needs wiring into the cabinet. cabinetBeatsSetStatus(plugin, path, beat, status) resolves to the write result, with code and affected passed through from bob (tested with prose_anchor_has_folds). Until bob-cli-xs.3 lands, bob accepts cutting an anchor that has folds; the folds then show in the Needs a fix strip and Undo restores it.

[2026-12-14T02:03:40Z · bob-cli-xs.7] PROPOSED FOLLOW-UP: Prose Card "N to write" chip paints as a cramped default button — in the stock Obsidian theme its text touches the edges of a white box (light) in the measures row. Same on the clean base f3be246d, so it predates this phase; seen in a scratch vault, not checked in the live theme.

[2026-12-14T02:03:46Z · bob-cli-xs.7] PROPOSED FOLLOW-UP: two CPU-budget tests failed once under host load ~27 and passed 3/3 alone on this tree and on clean base f3be246d — already tracked: test-ledger-tools-task-link-marks-live viewport build 25.5 ms (bob-cli-rh) and nav-groups tree index 31.16 ms vs 30 (bob-cli-vi). Later full runs at lower load had 0 failures.

[2026-12-14T02:04:03Z · bob-cli-xs.7] Shipped in bob-plugins as bob-ledger-tools 1.187.23: the placed-count pill and the Beats cabinet on a bound Prose Card, with place / later / cut / open, Undo, and docs on the Prose Card and cabinets pages.
VERIFIED: 44 new tests over a real bob 0.9.0 report; full npm test on the merged tree 12,054 passed, 0 failed, 6 skipped; validate and docs:check pass. Driven in real Obsidian over a scratch vault with bob built from master: light, dark, Reading and narrow views, mouse and keyboard, a refused stale write rolled back, no exceptions, post.md byte-identical throughout.
BUDGET unbound card: before (f3be246d) repaint p50 0.35-0.39 ms, after 0.33-0.35 ms, 3 runs each; identical card HTML and identical bob runs. Added work is three O(1) map lookups per paint (pill, paint key, applies; ~17 ns each), not one.
BUDGET gesture: the row repaints synchronously, so it shows in the next frame. Write behind it, release bob on a 17-file scratch vault: p50 102 ms, p95 137 ms (n=40); p50 113 ms, p95 371 ms (n=100). There is no before number, since the gesture is new. Not timed on the live vault.
DEPLOY: bob plugins sync first refused a rebased clean build; resolved with the documented clean-tree sync, no -F. Dark on the live vault: the installed bob lacks prose_albums_v1 and no album is bound.
NOT HERE: Open sheet (bob-cli-xs.10) and the stranded-folds sheet (bob-cli-xs.8); see the HANDOFF notes.

## Dependencies

- **Depends on:** [bob-cli-xs.1](bob-cli-xs.1.md) ✓ · ⧖ 2026-12-13
- **Blocks:** [bob-cli-xs.10](bob-cli-xs.10.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xs.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.7/README.md) | [bob-cli-xs.7](bob-cli-xs.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@f73c112`](https://github.com/bobs-org/bob-plugins/commit/f73c112e31960bdde3a982c8b78784c802e91579) | feat(ledger-tools): show an album's beats on the post it feeds | [bob-cli-xs.7](bob-cli-xs.7.md) | 2026-12-13 21:05:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xs.13][1] | Collect measured budgets and follow-ups for the hand-off | 1 |
| read-by | [agent:bob-cli-xs.7][2] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-xs.9][3] | What beats_cabinet landed | 2 |
| read-by | [agent:bob-cli-xs.land][4] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-xt.8][5] | Need to know whether the Prose Albums cabinet registry prerequisite has landed | 1 |
| read-by | [agent:ir--code][6] | Check child notes for the same bob-plugins test failures | 1 |
| read-by | [agent:research.6m.cld][7] | Check the parallel epic the snapshots task names | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.13/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.7/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.9/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xt.8.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ir.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6m.cld/README.md

<!-- sase:referenced-by:end -->
