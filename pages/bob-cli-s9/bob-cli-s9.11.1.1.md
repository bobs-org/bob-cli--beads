# Bead: bob-cli-s9.11.1.1 — Instrument the shared maintenance lock and unify bounded polling

[Bead Pages](../README.md) / [bob-cli-s9.11.1](bob-cli-s9.11.1.md) / bob-cli-s9.11.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.11.md) · **Assignee:** `bob-cli-s9.11.1.1` · **Size:** medium
**Created:** 2026-11-30 11:20:22 EST · **Closed:** 2026-11-30 11:51:30 EST
**Plan:** [202611/reconcile\_lock.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/reconcile_lock.md)

## Description

lock-guard: introduce an owning maintenance-lock guard, owner diagnostics, monotonic timing, and a reusable injectable 150 ms polling helper; migrate existing lock consumers without changing their budgets or exit semantics.

## Notes

[2026-11-30T16:51:30Z · bob-cli-s9.11.1.1] Implemented an owning maintenance-lock guard with bounded owner metadata/diagnostics and injectable 150 ms deadline-clamped polling; migrated shared-lock consumers, including Gmail's shared-budget waiter. Verified cargo check --lib, all 10 native::ob lock tests, the Gmail shared-budget lock test, cargo fmt --check, git diff --check, and no remaining epic symbols.

## Dependencies

- **Blocks:** [bob-cli-s9.11.1.2](bob-cli-s9.11.1.2.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.11.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.11.1.1/README.md) | [bob-cli-s9.11.1.1](bob-cli-s9.11.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b0df92e`](https://github.com/bobs-org/bob-cli/commit/b0df92e7df8ea1a06837c38a0025f708945a556f) | feat(lock): instrument maintenance lock and unify polling | [bob-cli-s9.11.1.1](bob-cli-s9.11.1.1.md) | 2026-11-30 11:52:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.11.1.1][1] | Need the phase scope, prior notes, decisions, and design file before completing assigned work | 1 |
| read-by | [agent:bob-cli-s9.11.1.2][2] | check what lock-guard delivered for snapshot-inputs base | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.11.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.11.1.2/README.md

<!-- sase:referenced-by:end -->
