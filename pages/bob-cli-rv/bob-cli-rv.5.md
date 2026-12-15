# Bead: bob-cli-rv.5 — Navigation hotkeys stamp Rotten and Schedule entries

[Bead Pages](../README.md) / [bob-cli-rv](README.md) / bob-cli-rv.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ho](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ho.md) · **Assignee:** `bob-cli-rv.5` · **Size:** medium
**Created:** 2026-11-28 08:22:27 EST · **Closed:** 2026-11-28 11:30:41 EST
**Plan:** [202611/task\_log\_datetime\_stamps.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/task_log_datetime_stamps.md)

## Description

nav-rotten-schedule: add the generic plugin stamp formatter. Stamp every bob-navigation-hotkeys Rotten and Schedule writer and preview from one commit-time clock read per gesture, shared with that gesture's Work Log entries.

## Notes

[2026-11-28T15:36:03Z · bob-cli-rv.5--1] PROPOSED FOLLOW-UP: Investigate the existing ledger-tools Album Schema cabinet test failure — scripts/test-ledger-tools-cabinets-chrome.cjs:291 fails with false !== true on a clean committed tree when isolated with node --test --test-name-pattern="album Schema is closed when healthy and still resurfaces on problems" --require ./scripts/hermetic-bob-env.cjs scripts/test-ledger-tools-cabinets-chrome.cjs; the failing plugin and test are outside this phase.

[2026-11-28T16:30:41Z · bob-cli-rv.5--3] Verified: npm run build passed with generated bundles unchanged; npm run build:check passed. npm test exited 1 with 10,491/10,496 unit tests passing and one failure, the known clean-base ledger-tools Album Schema test at scripts/test-ledger-tools-cabinets-chrome.cjs:291 (false !== true), matching the existing proposed follow-up; all 28 performance tests passed. bob-navigation-hotkeys 2.107.18 deployed without force through the documented clean sync and descendant sync; bob plugins list reports synced. sase bead epic-symbols reported no remaining symbols.

## Dependencies

- **Depends on:** [bob-cli-rv.1](bob-cli-rv.1.md) ✓ · ⧖ 2026-11-28
- **Depends on:** [bob-cli-rv.2](bob-cli-rv.2.md) ✓ · ⧖ 2026-11-28
- **Blocks:** [bob-cli-rv.6](bob-cli-rv.6.md) ✓ · ⧖ 2026-11-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-rv.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-rv.5.md) | [bob-cli-rv.5](bob-cli-rv.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@9c4e777`](https://github.com/bobs-org/bob-plugins/commit/9c4e7775da5596a5fc04444138b4c14bb92ddb3f) | feat(navigation): stamp Rotten and Schedule logs | [bob-cli-rv.5](bob-cli-rv.5.md) | 2026-11-28 09:47:26 EST |
| bob-plugins | [`bob-plugins@4838be0`](https://github.com/bobs-org/bob-plugins/commit/4838be03b74647d633cb1c5c81bc0438aebdab1b) | fix(navigation): share commit stamps across log writers | [bob-cli-rv.5](bob-cli-rv.5.md) | 2026-11-28 10:41:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-rv.5--1][1] | Check the phase scope, notes, and remaining work after validation | 3 |
| read-by | [agent:bob-cli-rv.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-rv.5.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-rv.land/README.md

<!-- sase:referenced-by:end -->
