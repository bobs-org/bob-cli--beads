# Bead: bob-cli-bx — Reuse vault\_rewrite for bob ref rename without changing reference transaction behavior

[Bead Pages](../README.md) / bob-cli-bx

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-bj.12.land` · **Size:** large
**Created:** 2026-10-24 20:38:30 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-az][1] | Both can change the reference rename transaction; preserve PDF coordination and rollback semantics |
| related | [bead:bob-cli-b8][2] | The doctor proposal uses reference rename to repair identities; preserve the rename interface and behavior |
| related | [bead:bob-cli-cj][3] | bx would move rename onto vault_rewrite's shared lock/sync/commit transaction; fix the -b vs BOB_DIR pre-sync in whichever transaction rename ends up using |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-az/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-b8/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-cj/README.md

<!-- sase:links:end -->

## Description

Proposing bead: bob-cli-bj.4 PROPOSED FOLLOW-UP note 1. Verified at bob-cli d8a8f1f8: src/native/highlights_ref/rename/plan.rs execute path independently acquires maintenance and scan locks (190-245), pre-syncs (254), commits and recovers Git failures (347-413), and post-syncs (423); src/native/vault_rewrite/mod.rs now supplies a shared transaction used by theme and relation rename. Plan a behavior-preserving migration, first checking that the shared abstraction can retain PDF moves, scan locking, before-image restoration, reference identity checks, and existing JSON/exit codes. Add transaction coverage for those reference-specific invariants. This is a refactor proposal, not a known current reference defect. Searched all task statuses and the past week, and inspected active epics: no duplicate or active epic owns the migration. Related bob-cli-az changes PDF coordination in the same rename path; coordinate design with it.

---

\## Feature proposal

Move reference rename onto the shared vault_rewrite transaction while preserving reference-specific locks, PDF moves, rollback, identity, output, and sync behavior.

The approved bob-cli-bj rewrite-txn phase explicitly excluded reference rename and asked for this follow-up; relation and theme rename are already migrated.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-bx: Reuse vault_rewrite for bob ref rename without changing reference transaction behavior [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-c9.land][1] | Need the candidate report | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-c9.land/README.md

<!-- sase:referenced-by:end -->
