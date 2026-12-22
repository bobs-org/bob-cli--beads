# Bead: bob-cli-11y.5 — Strict ⌘X for ((, ~, ~~; silent merge deleted; scope bugs fixed

[Bead Pages](../README.md) / [bob-cli-11y](README.md) / bob-cli-11y.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9y.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9y.plan.md) · **Assignee:** `bob-cli-11y.5` · **Size:** medium
**Created:** 2026-12-21 10:35:45 EST · **Closed:** 2026-12-21 12:10:04 EST
**Plan:** [202612/task\_picker\_closed\_scope.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_picker_closed_scope.md)

## Description

mac-relation-scope: delete the silent zero-match merge, extend ⌘X to `~` / `~~`, gate ⌘X on a collapsed selection, and fix the fetch, index, flip, chip-reopen, and `.relation` allowClosed bugs. Add close badges and zero-subprocess empty states.

## Notes

[2026-12-21T17:09:45Z · bob-cli-11y.5] PROPOSED FOLLOW-UP: run Scripts/macos-ci-check and watch the exact-SHA macOS CI run to green for this phase tree (single-turn ceiling outlasted by ~40min CI; scratch typecheck-tests passed instead: all four test targets type-check, Linux suite 3649 tests green, docs-check green)

[2026-12-21T17:09:52Z · bob-cli-11y.5] PROPOSED FOLLOW-UP: capture Scripts/capture-perf-report before/after numbers for ~ open and the first Cmd-X toggle against the instrumented Mac app (needs a driven app session with signposts; return-toggle budgets belong to phase mac-scope-presentation)

[2026-12-21T17:10:04Z · bob-cli-11y.5] Strict Cmd-X for ~/~~ shipped: silent merge deleted (zero-match sends no -C), toggle extended to relation with collapsed-selection gate, fetch/index/flip/chip/allowClosed bugs fixed, close badges + zero-subprocess empty states with clickable Cmd-X. Verified: mac scratch typecheck-tests PASS all 4 targets, Linux swift test 3649 pass 0 fail, docs-check 449 pass. macOS CI watch + perf bench left as follow-ups.

## Dependencies

- **Depends on:** [bob-cli-11y.1](bob-cli-11y.1.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-11y.6](bob-cli-11y.6.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-11y.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.5/README.md) | [bob-cli-11y.5](bob-cli-11y.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@febc9e0`](https://github.com/bobs-org/bob-mac-capture/commit/febc9e01be09696ede3a5bb2ef0a5cd89b14b978) | feat(capture): share strict Cmd+X scope contract across ~ and ~~ pickers | [bob-cli-11y.5](bob-cli-11y.5.md) | 2026-12-21 12:11:59 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11y.5][1] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-11y.6--2][2] | Match close-note style from the previous phase | 1 |
| read-by | [agent:bob-cli-11y.8][3] | Sibling phase outcomes for the docs sweep | 1 |
| read-by | [agent:bob-cli-11y.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11y.6.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.8/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11y.land.md

<!-- sase:referenced-by:end -->
