# Bead: bob-cli-ux.7 — Task Card project cancel

[Bead Pages](../README.md) / [bob-cli-ux](README.md) / bob-cli-ux.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kg](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kg.md) · **Assignee:** `bob-cli-ux.7` · **Size:** medium
**Created:** 2026-12-06 09:02:26 EST · **Closed:** 2026-12-06 13:46:40 EST
**Plan:** [202612/project\_cancel\_takes\_its\_work.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/project_cancel_takes_its_work.md)

## Description

task-card: In bob-navigation-hotkeys, Task Card x on a lone ^prj shows bob's cascade preview, needs a second ↵ for large or multi-note cascades, applies through bob, and ends with a notice that has a guarded Undo. Every other nav ^prj cancel writer settles. Relation-stage copy flips, the move picker drops terminal projects, and the mobile fallback still works.

## Notes

[2026-12-06T18:46:25Z · bob-cli-ux.7] PROPOSED FOLLOW-UP: SV27 offer_close fixture drift — plugins task-status-cycler copy of tests/fixtures/offer_close/vectors.json lacks bob-cli SV27 (project_finished cancel takes work); scripts/test-task-status-cycler-successor-verdicts.cjs byte-for-byte test fails identically on clean plugins HEAD vs current bob-cli (npm test 11433 pass / 1 fail). Cycler phase bob-cli-ux.8 owns the copy.

[2026-12-06T18:46:40Z · bob-cli-ux.7] Task Card x on a lone ^prj delegates through api.projectLifecycle: preview, arming (>15 tasks or sub-project notes), refusal, apply via bob projects cancel, guarded Undo from write_images, and settle chip. Other nav ^prj writers keep JS then settle in runPostCancelEffects; missing capability or settle failure chips the fallback. Relation cancel copy flips to takes-its-work; complete stays open. Move picker drops closed-^prj destinations and parse/inbox-route refuse with bob-cli hint. Installed BobLedgerToolsProjectLifecycleMixin (phase-6 hole) so onload exposes the API. Verified: fragments under 1000; plugin-build mixin install; 154 targeted tests (project-cancel, cancel-task, inbox-route, relation-links, lifecycle, plugin-build); npm test 11433 pass / 1 fail (SV27 fixture, proposed follow-up for bob-cli-ux.8) and perf 47/47; docs:inventory:check; bundle ceilings; epic-symbols empty; bob plugins sync --no-pull of bob-navigation-hotkeys and bob-ledger-tools.

## Dependencies

- **Depends on:** [bob-cli-ux.6](bob-cli-ux.6.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-ux.9](bob-cli-ux.9.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-ux.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.7/README.md) | [bob-cli-ux.7](bob-cli-ux.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@e98fe2d`](https://github.com/bobs-org/bob-plugins/commit/e98fe2db7a89fa6dff96b52e2c836e63fdd85631) | feat(bob-navigation-hotkeys): cascade Task Card project cancel through bob | [bob-cli-ux.7](bob-cli-ux.7.md) | 2026-12-06 13:54:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ux.7][1] | Need the phase scope, design file, notes, and epic DECISIONS | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.7/README.md

<!-- sase:referenced-by:end -->
