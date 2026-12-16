# Bead: bob-cli-106.5 — Pure Tags stage model

[Bead Pages](../README.md) / [bob-cli-106](README.md) / bob-cli-106.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6z.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6z.plan.md) · **Assignee:** `bob-cli-106.5` · **Size:** medium
**Created:** 2026-12-16 12:30:32 EST · **Closed:** 2026-12-16 14:38:18 EST
**Plan:** [202612/task\_card\_tags.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_card_tags.md)

## Description

tags-stage-model: Build the DOM-free model. It covers rows, draft toggles, radio-like group swaps, tri-state batch rows, writer-owned refusals, accelerator and overtype handling, consequence clauses, diff chips, the line preview, and the per-target edit plan with the walk-resolving flag.

## Notes

[2026-12-16T19:24:44Z · bob-cli-106.5] PROPOSED FOLLOW-UP: Extend the Rust and JavaScript task-line tag twins to accept Bob Next [*] and Blocked [?] task markers — taskLineTagsApply currently returns unfamiliar_layout / "edit the line by hand" for both, preventing the approved #hide-on-Next and agent-on-Blocked edits. Reproduced on the unchanged twins from bob-cli-106.2 and bob-cli-106.4; no task bead currently tracks it.

[2026-12-16T19:38:18Z · bob-cli-106.5] Implemented the DOM-free Task Card Tags stage model, integrated the plugin fragments and focused test, and verified npm run build, the focused 13-test suite, and the full workspace docs-check. Synced bob-navigation-hotkeys and confirmed no epic symbols remain; recorded the task-line [*]/[?] marker gap as a proposed follow-up.

## Dependencies

- **Depends on:** [bob-cli-106.1](bob-cli-106.1.md) ✓ · ⧖ 2026-12-16
- **Depends on:** [bob-cli-106.4](bob-cli-106.4.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-106.6](bob-cli-106.6.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-106.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-106.5/README.md) | [bob-cli-106.5](bob-cli-106.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`702041d`](https://github.com/bobs-org/bob-cli/commit/702041dc0cfde4fa409d5c2382c82b3c4c39a38d) | docs(decisions): publish task card tags decision | [bob-cli-106.5](bob-cli-106.5.md) | 2026-12-16 14:39:55 EST |
| bob-plugins | [`bob-plugins@cd47102`](https://github.com/bobs-org/bob-plugins/commit/cd4710202fe27352a3a21de2124ca3a5aaef9194) | feat(navigation): add task card tags stage model | [bob-cli-106.5](bob-cli-106.5.md) | 2026-12-16 14:40:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-106.5][1] | Need the phase scope, design file, prior notes, and governing decisions | 1 |
| read-by | [agent:bob-cli-106.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-106.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-106.land.md

<!-- sase:referenced-by:end -->
