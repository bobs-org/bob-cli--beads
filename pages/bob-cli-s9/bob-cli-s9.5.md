# Bead: bob-cli-s9.5 — Lock-free vault-sync precheck and vault git tuning

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.5

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.5` · **Size:** medium
**Created:** 2026-11-30 10:22:04 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

sync-lock: make bob vault-sync run its read-only work check (recovery markers, git status, ls-remote) before taking bob_sync.lock and exit without the lock when there is no work, re-verifying under the lock otherwise, and idempotently enable the vault repo's untracked cache, commit graph, and macOS fsmonitor.

## Dependencies

- **Blocks:** [bob-cli-s9.11](bob-cli-s9.11.md) ◐ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ◐ · ⧖ 2026-11-30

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
| read-by | [agent:bob-cli-s9.5--1][1] | Need phase scope, recorded work, and design file before triaging its check failure | 1 |
| read-by | [agent:gm][2] | Map phase dependencies for breaking-change review | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.5.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md

<!-- sase:referenced-by:end -->
