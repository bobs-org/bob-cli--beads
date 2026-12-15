# Bead: bob-cli-ux.4 — bob projects cancel and reopen

[Bead Pages](../README.md) / [bob-cli-ux](README.md) / bob-cli-ux.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kg](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kg.md) · **Assignee:** `bob-cli-ux.4` · **Size:** medium
**Created:** 2026-12-06 09:02:26 EST · **Closed:** 2026-12-06 12:54:13 EST
**Plan:** [202612/project\_cancel\_takes\_its\_work.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/project_cancel_takes_its_work.md)

## Description

commands: Add bob projects cancel and bob projects reopen. Each one edits the ^prj line and runs the sync pipeline in a single guarded transaction, with an authoritative --dry-run preview, refusals, JSON with write_images, readable human output, help, and docs.

## Notes

[2026-12-06T17:54:13Z · bob-cli-ux.4] Implemented bob projects cancel/reopen: staged ^prj edit + sync pipeline in one guarded transaction, dry-run parity, refusals/no-ops, JSON with write_images, human output, help, docs, completion kinds, ledger catalog rows. Verified: cargo fmt/clippy clean, full workspace suite 51 suites 14681 passed 0 failed, just docs-gen/docs-check pass.

## Dependencies

- **Depends on:** [bob-cli-ux.2](bob-cli-ux.2.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-ux.6](bob-cli-ux.6.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-ux.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.4/README.md) | [bob-cli-ux.4](bob-cli-ux.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b0cf3ef`](https://github.com/bobs-org/bob-cli/commit/b0cf3efb4d90c7e80c40e5242dc39f79298e17ee) | feat(projects): add cancel and reopen commands with guarded sync transaction | [bob-cli-ux.4](bob-cli-ux.4.md) | 2026-12-06 12:55:30 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ux.4][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-ux.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.land/README.md

<!-- sase:referenced-by:end -->
