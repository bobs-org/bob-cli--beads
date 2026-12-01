# Bead: bob-cli-s9.13 — Real-Obsidian profiling harness and plugin performance budgets

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.13

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.13` · **Size:** large
**Created:** 2026-11-30 10:22:04 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:1c3b94ef2ea57bb1b3d46e59 | handoff baseline for startup/editor/gesture/acceptance phases |
| related | file:explicit:b48176ab5bf6f92d4134f793 | handoff baseline for startup/editor/gesture/acceptance phases |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

perf-harness: in bob-plugins, profile real Obsidian under xvfb against a private scratch copy of the vault to attribute gesture cost by plugin, and add bundle-size ceilings and a synthetic-keystroke CPU budget to npm test.

## Notes

[2026-11-30T15:33:05Z · bob-cli-s9.13] Planning-only checkpoint: checked the phase notes and clean bob-plugins HEAD 460476d8; no prior implementation of this phase is present. Reused startup-smoke/CDP and CPU-test infrastructure in a validated three-phase child epic: profiler and budgets independently, then real-vault baseline evidence. The ledger harness currently omits ViewPlugin, so the new CPU gate must prove extension registration and update coverage. Athena Node 20.19.2 supports the existing CDP client with --experimental-websocket. No production files changed and the phase is not complete. Child-epic land must verify the evidence and epic-symbol cleanup before closing bob-cli-s9.13; never close bob-cli-s9.

[2026-11-30T16:50:29Z · 1ib--code] Dataview pills are on by Bryan's approved dataview_pills = restore decision: keep prettyRenderInlineFieldsInLivePreview true, measure plugin budgets with pills enabled, and do not turn them off as a performance lever without asking Bryan.

## Dependencies

- **Blocks:** [bob-cli-s9.14](bob-cli-s9.14.md) ◐ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.15](bob-cli-s9.15.md) ◐ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.16](bob-cli-s9.16.md) ◐ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ◐ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.13](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.md) | [bob-cli-s9.13](bob-cli-s9.13.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ib--code][1] | Check current phase states and required guard-note targets before implementing the approved plan | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--1][2] | Reread parent phase scope and notes before completion | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--2][2] | Verify the parent phase notes, scope, and permitted closure | 2 |
| read-by | [agent:bob-cli-s9.13.1.land--3][2] | Recheck phase parent scope and close criteria before closeout | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--4][2] | Review parent bead scope and landing notes before finishing the profiler harness | 1 |
| read-by | [agent:gm][3] | Map phase dependencies for breaking-change review | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ib.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md

<!-- sase:referenced-by:end -->
