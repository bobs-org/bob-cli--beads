# Bead: bob-cli-xt.5 — Reading copies printed from the kept text

[Bead Pages](../README.md) / [bob-cli-xt](README.md) / bob-cli-xt.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6m.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6m.plan.md) · **Assignee:** `bob-cli-xt.5` · **Size:** medium
**Created:** 2026-12-13 20:24:14 EST · **Closed:** 2026-12-14 03:52:40 EST
**Plan:** [202612/prose\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_snapshots.md)

## Description

reading_copy: Make the default mode print the PDF from the archived bytes and file the reference and reading task through existing intake, with a sticky parent, automatic same-day rereads, retry, honest partial failure, and archiving from `bob ref create`.

## Notes

[2026-12-14T08:52:40Z · bob-cli-xt.5] Implemented the reading-copy phase: snapshots render from verified archived bytes through standard Highlights intake, with sticky parent resolution, same-day rereads, retry/again, partial failure states and per-version locks; plain prose ref create archives first. Added prose_snapshot_write_v1, updated docs and generated CLI reference. Verified: 14 prose snapshot CLI tests, plan JSON unit test, cargo check, docs generation, docs check (449 passed, 1 skipped), formatting and diff checks. epic-symbols reports none.

## Dependencies

- **Depends on:** [bob-cli-xt.4](bob-cli-xt.4.md) ✓ · ⧖ 2026-12-13
- **Blocks:** [bob-cli-xt.9](bob-cli-xt.9.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xt.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.5/README.md) | [bob-cli-xt.5](bob-cli-xt.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f3f35b3`](https://github.com/bobs-org/bob-cli/commit/f3f35b3ebe7fadf3484a7a3473f0e5fe2ae9f5a8) | feat(prose): print reading copies from kept snapshots | [bob-cli-xt.5](bob-cli-xt.5.md) | 2026-12-14 04:29:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xt.5][1] | Need the phase scope and design file | 4 |
| read-by | [agent:bob-cli-xt.9][2] | check dependency state for snapshot_sheet | 1 |
| read-by | [agent:ir--code][3] | Check child notes for the same bob-plugins test failures | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.9/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ir.md

<!-- sase:referenced-by:end -->
