# Bead: bob-cli-s9.5 — Lock-free vault-sync precheck and vault git tuning

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.5` · **Size:** medium
**Created:** 2026-11-30 10:22:04 EST · **Closed:** 2026-11-30 11:11:07 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

sync-lock: make bob vault-sync run its read-only work check (recovery markers, git status, ls-remote) before taking bob_sync.lock and exit without the lock when there is no work, re-verifying under the lock otherwise, and idempotently enable the vault repo's untracked cache, commit graph, and macOS fsmonitor.

## Notes

[2026-11-30T16:11:07Z · bob-cli-s9.5--2] Verified cargo fmt --all and just check (exit 0; ToolRun 8feb200cd78181060691127dd550de6e). epic-symbols reported no --epic-symbol entries.

## Dependencies

- **Blocks:** [bob-cli-s9.11](bob-cli-s9.11.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.5.md) | [bob-cli-s9.5](bob-cli-s9.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2bdc826`](https://github.com/bobs-org/bob-cli/commit/2bdc8265af18d1bbad6d96fefaf97be8409f5732) | feat(vault-sync): avoid the maintenance lock when current | [bob-cli-s9.5](bob-cli-s9.5.md) | 2026-11-30 10:49:20 EST |
| bob-cli | [`9c30068`](https://github.com/bobs-org/bob-cli/commit/9c300684af088a0ed6d5edb65f4267c4651d5d1b) | fix(vault-sync): satisfy precheck clippy lint | [bob-cli-s9.5](bob-cli-s9.5.md) | 2026-11-30 10:58:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ib--code][1] | Check current phase states and required guard-note targets before implementing the approved plan | 1 |
| read-by | [agent:bob-cli-s9.5--1][2] | Need phase scope, recorded work, and design file before triaging its check failure | 1 |
| read-by | [agent:bob-cli-us.land][3] | Need the child scope for the fsmonitor change | 1 |
| read-by | [agent:gm][4] | Map phase dependencies for breaking-change review | 1 |
| read-by | [agent:gm.f0][5] | Follow-up risk review: check worker notes on in-progress phases for new breakage facts | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ib.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.5.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm.f0/README.md

<!-- sase:referenced-by:end -->
