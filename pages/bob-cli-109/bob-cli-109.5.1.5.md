# Bead: bob-cli-109.5.1.5 — Handle selected Task Links and verify the complete gesture

[Bead Pages](../README.md) / [bob-cli-109.5.1](bob-cli-109.5.1.md) / bob-cli-109.5.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-109.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.5.md) · **Assignee:** `bob-cli-109.5.1.5` · **Size:** medium
**Created:** 2026-12-17 10:54:12 EST · **Closed:** 2026-12-17 14:45:38 EST
**Plan:** [202612/took\_ctrl\_enter.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/took_ctrl_enter.md)

## Description

link_close: cover single-target linked closes and reopens, prevent parent fallback, document the gesture and test with a locally built bob.

## Notes

[2026-12-17T19:31:02Z · bob-cli-109.5.1.5] PROPOSED FOLLOW-UP: Account for the Took raw input role in prior reports — test-prose-field-roles.cjs failed identically on clean bob-plugins 4f18f0a7 at 249zc-plugin-took-card-modal.js:260, also reported on 109 and 109.5.1.3. The literal duration token annotation is included here, so no separate fix is needed.

[2026-12-17T19:39:22Z · bob-cli-109.5.1.5] PROPOSED FOLLOW-UP: Investigate intermittent nav tree CPU benchmark failure — bob-plugins scripts/test-ledger-tools-nav-groups-tree-performance.cjs measured 33 ms against its 30 ms best-of-five limit during npm test. Both tests passed on the immediate isolated rerun against the same plugin bundle, and this phase does not change the tree index.

[2026-12-17T19:45:38Z · bob-cli-109.5.1.5] Implemented Ctrl+Enter Took for selected plain and embedded Task Links with guarded reopen, successor, walk and failure handling. Preserved Blocked and unresolved fallback and recurring routes. Fixed Bob tracking of a recorded block carrying child notes. Verified a locally built bob at 14:53 in isolated vaults, including READ 14:50–14:55 with original close minute, FIX, sibling, child notes, picked successor, alias embed, zero, off-clock, cancel and guarded reopens. All 18 link tests and 61 focused CLI tests passed. Eligibility fixtures match, cargo fmt, npm build, build:check, validate, npm test (12,861 unit and 53 performance passed, 7 skipped), npm run docs:check and mounted just docs-check passed. Synced both plugin bundles without force and confirmed up to date. No epic symbols.

## Dependencies

- **Depends on:** [bob-cli-109.5.1.4](bob-cli-109.5.1.4.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-109.5.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.5.1.5/README.md) | [bob-cli-109.5.1.5](bob-cli-109.5.1.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`cf0d0b1`](https://github.com/bobs-org/bob-cli/commit/cf0d0b16542cc9b159ac9f563c51ba865843dd0d) | fix(capture): track the new Took block when moving child notes | [bob-cli-109.5.1.5](bob-cli-109.5.1.5.md) | 2026-12-17 14:47:01 EST |
| bob-plugins | [`bob-plugins@92f3a5e`](https://github.com/bobs-org/bob-plugins/commit/92f3a5e89284aea32895085533e61003c84fc58e) | feat(task-status-cycler): handle Took on selected Task Links | [bob-cli-109.5.1.5](bob-cli-109.5.1.5.md) | 2026-12-17 14:47:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-109.5.1.5][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.5.1.5/README.md

<!-- sase:referenced-by:end -->
