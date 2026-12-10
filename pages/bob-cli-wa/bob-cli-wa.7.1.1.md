# Bead: bob-cli-wa.7.1.1 — Book detail service and Reading Board progress

[Bead Pages](../README.md) / [bob-cli-wa.7.1](bob-cli-wa.7.1.md) / bob-cli-wa.7.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wa.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.7.md) · **Assignee:** `bob-cli-wa.7.1.1` · **Size:** medium
**Created:** 2026-12-09 23:58:49 EST · **Closed:** 2026-12-10 01:00:31 EST
**Plan:** [202612/book\_chapter\_surfaces.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/book_chapter_surfaces.md)

## Description

book_data: preserve book rollups, load bounded chapter detail outside paint, expose a shared read-only API, and add Reading Board kickers.

## Notes

[2026-12-10T06:00:25Z · bob-cli-wa.7.1.1--4] Implemented optional validated book rollups, shared bounded asynchronous book-detail caching and lookup, and Reading Board book progress kickers with accessible card/compact-row rendering. Verification succeeded with exit 0: npm run build && node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-ledger-tools-ref-library-report.cjs scripts/test-ledger-tools-reading-board-data.cjs scripts/test-ledger-tools-reading-board-models.cjs scripts/test-ledger-tools-reading-board-block.cjs && npm test && npm run validate && npm run docs:check && bob plugins sync. Focused run: 63 tests passed, 0 failed. Deployment succeeded: 2 copied, 0 skipped, 32 unchanged; backup /home/bryan/.local/state/bob-cli/plugin-backups/20261210-005535. epic-symbols reported no --epic-symbol entries.

[2026-12-10T06:00:31Z · bob-cli-wa.7.1.1--4] book_data implementation verified and deployed. The complete build, focused Reading Board/ref library tests (63 passed, 0 failed), npm test, validate, docs:check, and bob plugins sync chain completed with exit 0; sync copied 2 plugins and left 32 unchanged. epic-symbols was clear. Closing only this assigned phase.

## Dependencies

- **Blocks:** [bob-cli-wa.7.1.2](bob-cli-wa.7.1.2.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-wa.7.1.3](bob-cli-wa.7.1.3.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wa.7.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.7.1.1.md) | [bob-cli-wa.7.1.1](bob-cli-wa.7.1.1.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@5c8cb6e`](https://github.com/bobs-org/bob-plugins/commit/5c8cb6e60d2960fcc827d87c5cb3dd7d59889d2d) | feat(book-progress): add detail cache and board rollups | [bob-cli-wa.7.1.1](bob-cli-wa.7.1.1.md) | 2026-12-10 00:25:20 EST |
| bob-plugins | [`bob-plugins@7823f4f`](https://github.com/bobs-org/bob-plugins/commit/7823f4f78d9c35b0675d135bbfaebcb753aa4003) | fix(book-progress): settle detail refresh and board tests | [bob-cli-wa.7.1.1](bob-cli-wa.7.1.1.md) | 2026-12-10 00:39:39 EST |
| bob-plugins | [`bob-plugins@62c9da9`](https://github.com/bobs-org/bob-plugins/commit/62c9da97edd0c7f0d941aeb754ba5d1f7df302e3) | feat(bob-ledger-tools): add book progress and detail service | [bob-cli-wa.7.1.1](bob-cli-wa.7.1.1.md) | 2026-12-10 00:44:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wa.7.1.1--1][1] | Need the phase scope, design file, prior notes, and epic decisions before finishing verification | 1 |
| read-by | [agent:bob-cli-wa.7.1.1--2][1] | Need the assigned phase scope and existing verification notes before completing its failed gate | 1 |
| read-by | [agent:bob-cli-wa.7.1.2][2] | Need book_data close notes, APIs, and parent epic decisions before cabinet work | 1 |
| read-by | [agent:bob-cli-wa.7.1.3][3] | Need prior phase evidence | 1 |
| read-by | [agent:bob-cli-wa.7.1.land--1][4] | Review all closed child phases and their implementation/verification notes before integration closeout | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.7.1.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.7.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.7.1.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.7.1.land.md

<!-- sase:referenced-by:end -->
