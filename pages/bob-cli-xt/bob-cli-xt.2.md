# Bead: bob-cli-xt.2 — The write-once store, one history, and the card's data

[Bead Pages](../README.md) / [bob-cli-xt](README.md) / bob-cli-xt.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6m.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6m.plan.md) · **Assignee:** `bob-cli-xt.2` · **Size:** medium
**Created:** 2026-12-13 20:24:14 EST · **Closed:** 2026-12-13 22:15:30 EST
**Plan:** [202612/prose\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_snapshots.md)

## Description

snapshot_store: Build the .bob/prose-snapshots store (publish, verify, read), the history that joins it with existing reading copies, the read-only `bob prose snapshots` command, the additive `snapshots` data on the prose plan, and doctor rows.

## Notes

[2026-12-14T03:15:30Z · bob-cli-xt.2] Implemented the prose snapshot v1 store and readback verification, history/read-copy joining, read-only list and exact-byte print CLI, outline data/capability, completion/catalog/doctor integration, and docs. Verified cargo check, both snapshot CLI tests, just docs-gen, just docs-check (449 passed, 1 skipped), just check (Clippy; 9,634 library and 4,945 CLI tests passed; all workspace targets green), live read-only history listing against ~/bob, and git diff --check.

## Dependencies

- **Blocks:** [bob-cli-xt.4](bob-cli-xt.4.md) ✓ · ⧖ 2026-12-13
- **Blocks:** [bob-cli-xt.8](bob-cli-xt.8.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xt.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.2/README.md) | [bob-cli-xt.2](bob-cli-xt.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`6f7fe21`](https://github.com/bobs-org/bob-cli/commit/6f7fe21300bf45802b5ec3439f012670b4084497) | feat(prose): add verified snapshot history | [bob-cli-xt.2](bob-cli-xt.2.md) | 2026-12-13 23:04:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xt.2][1] | Need the phase scope, notes, and design file before continuing the assigned work | 1 |
| read-by | [agent:bob-cli-xt.4][2] | Predecessor phase notes: the store and card data I build on | 1 |
| read-by | [agent:ir--code][3] | Check child notes for the same bob-plugins test failures | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ir.md

<!-- sase:referenced-by:end -->
