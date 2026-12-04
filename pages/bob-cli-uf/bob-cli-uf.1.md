# Bead: bob-cli-uf.1 — bob-cli: item-start . types @ and \\ types #

[Bead Pages](../README.md) / [bob-cli-uf](README.md) / bob-cli-uf.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.68.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.68.final.w0.md) · **Assignee:** `bob-cli-uf.1` · **Size:** medium
**Created:** 2026-12-04 12:46:06 EST · **Closed:** 2026-12-04 13:25:40 EST
**Plan:** [202612/item\_start\_alias\_restore.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/item_start_alias_restore.md)

## Description

bob: swap the item-start dispatch so `.` reaches route_item_start and `\` reaches hash_item_start, flip the tip candidates, help, docs, and the tests pinning the crossed mapping, and bench the capture-rewrite lane.

## Notes

[2026-12-04T18:25:20Z · bob-cli-uf.1] PROPOSED FOLLOW-UP: sase-rustc-wrapper/sccache served the change binary for a pristine base worktree (0.16s release build byte-identical to the changed tree); bench A/B must bypass the wrapper until the cache key is fixed

[2026-12-04T18:25:40Z · bob-cli-uf.1] Restored item-start aliases: '.' reaches route_item_start ('@'), '\' reaches hash_item_start ('#'); tips, help, docs, glossary:capture-alias, and tests flipped. Verified: lib 1006 pass, CLI rewrite 74 pass, full suite 14532 pass 0 fail, fmt/lint/docs-check green, bench shows no regression (change p50 <= base in both orders). Work left uncommitted for the land agent.

## Dependencies

- **Blocks:** [bob-cli-uf.2](bob-cli-uf.2.md) ◐ · ⧖ 2026-12-04

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-uf.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uf.1/README.md) | [bob-cli-uf.1](bob-cli-uf.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b6c3fdb`](https://github.com/bobs-org/bob-cli/commit/b6c3fdbb303fc5b1d06f8ed4f2fe692b3a82c5c4) | feat(capture): type @ from an item-start dot and # from an item-start backslash | [bob-cli-uf.1](bob-cli-uf.1.md) | 2026-12-04 13:26:46 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uf.1][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uf.1/README.md

<!-- sase:referenced-by:end -->
