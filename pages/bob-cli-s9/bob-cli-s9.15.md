# Bead: bob-cli-s9.15 — Editor hot path in the Bob plugins

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.15

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.15` · **Size:** large
**Created:** 2026-11-30 10:22:04 EST · **Closed:** 2026-12-03 21:59:24 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

plugin-editor: viewport-scope the full-document ViewPlugins, stop rebuilding decorations on pure selection changes, and fold the per-line mark plugins into shared passes, guided by the harness attribution and enforced by its keystroke budget.

## Notes

[2026-11-30T16:50:20Z · 1ib--code] Dataview pills are on by Bryan's approved dataview_pills = restore decision: keep prettyRenderInlineFieldsInLivePreview true, measure editor budgets with pills enabled, and do not turn them off as a performance lever without asking Bryan.

[2026-12-01T21:48:06Z · bob-cli-s9.15] PLANNING CHECKPOINT: inspected clean bob-plugins 52934af1650fbb01060701047cf6e42ec8239ffd and the accepted clean profiler artifacts file:explicit:9a6ac033e191a03a2f5104b2 and file:explicit:b4247d85a1102092eee5f0f2. Targeted editor work has not landed; no prior implementation remainder is recorded. Validated an eight-phase child epic (shared editor facts; daily/mail; task structure; task marks; link marks; chips; card hosts; acceptance) with explicit dependencies and unchanged Dataview pills. Current athena Node 20.19.2 synthetic gate passed 2/2: typing best/median/p95 12.61/13.52/15.81 ms, cursor+viewport 12.08/12.36/13.79 ms, first use 40.97 ms; high host load 25.9/16.2/13.5. The gate lacks a pure-selection lane and the newly landed anatomy renderer; the plan covers both without relaxing legacy budgets. No production files changed. epic-symbols found no entries for bob-cli-s9.15. Submitting sase_plan_plugin_editor_hot_path.md for approval; implementation and closure remain pending, with no ancestor closure authorized.

## Dependencies

- **Depends on:** [bob-cli-s9.13](bob-cli-s9.13.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.2](bob-cli-s9.2.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.md) | [bob-cli-s9.15](bob-cli-s9.15.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ib--code][1] | Check current phase states and required guard-note targets before implementing the approved plan | 1 |
| read-by | [agent:bob-cli-s9.15.1.5][2] | Need parent-phase decisions and notes for this plugin performance work | 1 |
| read-by | [agent:bob-cli-s9.15.1.land--2][3] | Need parent phase state before planned epic-symbols closure | 1 |
| read-by | [agent:bob-cli-s9.15.1.land--3][3] | Check parent phase requirements before completing the child landing | 1 |
| read-by | [agent:bob-cli-s9.15.1.land--4][3] | Resume parent phase landing checklist and verify current state | 1 |
| read-by | [agent:bob-cli-s9.15.1.land--5][3] | Confirm parent phase status before normal closeout | 2 |
| read-by | [agent:bob-cli-s9.15.1.land--9][3] | Need the parent phase lifecycle and descendants before normal closeout | 1 |
| read-by | [agent:bob-cli-s9.15.1.land--b][3] | Verify the parent editor phase status after normal child closeout | 2 |
| read-by | [agent:gm][4] | Map phase dependencies for breaking-change review | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ib.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md

<!-- sase:referenced-by:end -->
