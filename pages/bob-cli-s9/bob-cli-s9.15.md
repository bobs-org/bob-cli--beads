# Bead: bob-cli-s9.15 — Editor hot path in the Bob plugins

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.15

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.15` · **Size:** large
**Created:** 2026-11-30 10:22:04 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

plugin-editor: viewport-scope the full-document ViewPlugins, stop rebuilding decorations on pure selection changes, and fold the per-line mark plugins into shared passes, guided by the harness attribution and enforced by its keystroke budget.

## Notes

[2026-11-30T16:50:20Z · 1ib--code] Dataview pills are on by Bryan's approved dataview_pills = restore decision: keep prettyRenderInlineFieldsInLivePreview true, measure editor budgets with pills enabled, and do not turn them off as a performance lever without asking Bryan.

## Dependencies

- **Depends on:** [bob-cli-s9.13](bob-cli-s9.13.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ◐ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.2](bob-cli-s9.2.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15/README.md) | [bob-cli-s9.15](bob-cli-s9.15.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ib--code][1] | Check current phase states and required guard-note targets before implementing the approved plan | 1 |
| read-by | [agent:gm][2] | Map phase dependencies for breaking-change review | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ib.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md

<!-- sase:referenced-by:end -->
