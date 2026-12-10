# Bead: bob-cli-wa.5.1.2 — Execute book promotion through overwrite recovery

[Bead Pages](../README.md) / [bob-cli-wa.5.1](bob-cli-wa.5.1.md) / bob-cli-wa.5.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wa.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.5.md) · **Assignee:** `bob-cli-wa.5.1.2` · **Size:** medium
**Created:** 2026-12-09 19:18:36 EST · **Closed:** 2026-12-09 22:35:42 EST
**Plan:** [202612/book\_overwrite\_promotion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/book_overwrite_promotion.md)

## Description

transaction: consume the promotion overlay inside the existing overwrite transaction, including all preimages, scoped writes, verification, rollback, recovery, and one scoped commit. Test via the existing local transaction seam.

## Notes

[2026-12-10T03:35:42Z · bob-cli-wa.5.1.2--3] Verified cargo test --lib native::highlights_ref::overwrite::execute::tests::book_ passed: 4 passed, 0 failed. cargo fmt --check and git diff --check passed; no temporary verification diagnostics remain, and epic-symbols reported none.

## Dependencies

- **Depends on:** [bob-cli-wa.5.1.1](bob-cli-wa.5.1.1.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-wa.5.1.3](bob-cli-wa.5.1.3.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wa.5.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.5.1.2.md) | [bob-cli-wa.5.1.2](bob-cli-wa.5.1.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`67ca1ea`](https://github.com/bobs-org/bob-cli/commit/67ca1eaf6fd3644ff2f367bbd15647460ba90b81) | feat(highlights): implement book promotion transaction | [bob-cli-wa.5.1.2](bob-cli-wa.5.1.2.md) | 2026-12-09 20:59:51 EST |
| bob-cli | [`23c4d7f`](https://github.com/bobs-org/bob-cli/commit/23c4d7f3c8e813e428f608f58da49163478b606e) | fix(highlights): align book overwrite verification and recovery | [bob-cli-wa.5.1.2](bob-cli-wa.5.1.2.md) | 2026-12-09 22:30:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wa.5.1.2--1][1] | Need the phase scope, design file, and recorded notes before fixing the failed promotion tests | 1 |
| read-by | [agent:bob-cli-wa.5.1.2--2][1] | Need the assigned phase scope and current completion criteria before fixing and closing it | 1 |
| read-by | [agent:bob-cli-wa.5.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.5.1.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.5.1.land.md

<!-- sase:referenced-by:end -->
