# Bead: bob-cli-15g.1.7 — Clear launched notes and say so plainly

[Bead Pages](../README.md) / [bob-cli-15g.1](bob-cli-15g.1.md) / bob-cli-15g.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15g.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15g.plan.md) · **Assignee:** `bob-cli-15g.1.7` · **Size:** medium
**Created:** 2026-12-23 21:07:34 EST · **Closed:** 2026-12-24 06:19:28 EST
**Plan:** [202612/keep\_notes\_launch\_agents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/keep_notes_launch_agents.md)

## Description

pull: group the pull output, archive launched notes without importing them, and update list, status, the badge and doctor.

## Notes

[2026-12-24T11:19:28Z · bob-cli-15g.1.7] pull prints groups (imported / already in the vault / with an agent / no agent started / left in Keep) and never imports a handed-over note: launched, refused and withdrawn notes are archived only; waiting, queued, problem and held notes stay; text edited in after the handoff is filed as a revised task beside the first, without #agent; -i imports a waiting, problem or held note. list shows agent, start time and task; status JSON has keep.agents and pull no longer counts these notes; indicator vector K15 added (only launched notes: hidden) with K1-K14 unchanged; doctor has a sync check; stuck notes (30 min) name the writer host. docs/gkeep.md and the CLI reference updated. Verified on the final tree: sase tool run check succeeded (run 340efe353c8132c1fc87dd933b861544), just docs-check passed. Tests use the fake adapter only; no live Keep command was run and the vault was not touched.

## Dependencies

- **Depends on:** [bob-cli-15g.1.6](bob-cli-15g.1.6.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [bob-cli-15g.1.8](bob-cli-15g.1.8.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15g.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.7/README.md) | [bob-cli-15g.1.7](bob-cli-15g.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4d991f3`](https://github.com/bobs-org/bob-cli/commit/4d991f3b2b8db98637b84d1e43dff5ff70e1daf8) | feat(gkeep)!: clear launched Keep notes without importing them | [bob-cli-15g.1.7](bob-cli-15g.1.7.md) | 2026-12-24 06:20:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15g.1.6][1] | Avoid overlapping with the pull phase | 1 |
| read-by | [agent:bob-cli-15g.1.7][2] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-15g.1.8][3] | Need earlier phase notes for the drill | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.7/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.8/README.md

<!-- sase:referenced-by:end -->
