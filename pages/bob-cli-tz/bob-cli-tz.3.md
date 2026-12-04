# Bead: bob-cli-tz.3 — Guarded deletes in the host-catalog transaction

[Bead Pages](../README.md) / [bob-cli-tz](README.md) / bob-cli-tz.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7g.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7g.final.w0.md) · **Assignee:** `bob-cli-tz.3` · **Size:** small
**Created:** 2026-12-03 16:29:58 EST · **Closed:** 2026-12-03 16:51:25 EST
**Plan:** [202612/album\_tracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_tracks.md)

## Description

txn_removals: teach `host_catalog::txn` exact-preimage file removals that roll back by restoring bytes, prune directories they empty, and commit the deletions in the same scoped commit, without changing any existing caller's behaviour.

## Notes

[2026-12-03T21:51:25Z · bob-cli-tz.3] Implemented exact-preimage guarded removals in host_catalog transactions, with byte-exact rollback, safe no-clobber restoration, empty-directory pruning that retains album roots, and scoped commits including deletions. Verified with cargo test host_catalog::txn::tests --lib (20 passed), cargo fmt --all -- --check, git diff --check, and epic-symbols (none remain).

## Dependencies

- **Blocks:** [bob-cli-tz.6](bob-cli-tz.6.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-tz.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.3/README.md) | [bob-cli-tz.3](bob-cli-tz.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`6d5b2c4`](https://github.com/bobs-org/bob-cli/commit/6d5b2c49dd26afd607380b93d6b5bc30db6c35ba) | feat(host-catalog): add guarded transactional removals | [bob-cli-tz.3](bob-cli-tz.3.md) | 2026-12-03 16:52:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tu.land][1] | Verify ownership of the host-catalog lint reported by bob-cli-tu.2 | 1 |
| read-by | [agent:bob-cli-tz.3][2] | Confirm closed status and final phase note | 4 |
| read-by | [agent:bob-cli-tz.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tu.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-tz.land.md

<!-- sase:referenced-by:end -->
