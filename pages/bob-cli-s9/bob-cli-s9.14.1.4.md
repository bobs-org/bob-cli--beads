# Bead: bob-cli-s9.14.1.4 — Consolidate minute timers and catch up on visibility

[Bead Pages](../README.md) / [bob-cli-s9.14.1](bob-cli-s9.14.1.md) / bob-cli-s9.14.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.14](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.14.md) · **Assignee:** `bob-cli-s9.14.1.4` · **Size:** medium
**Created:** 2026-12-01 16:48:40 EST · **Closed:** 2026-12-02 00:42:54 EST
**Plan:** [202612/plugin\_background.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_background.md)

## Description

minute-ticker: move ledger-tools minute callbacks to one lifecycle-owned ticker that sleeps while hidden and catches up exactly once on restoration, including across midnight.

## Notes

[2026-12-02T05:42:54Z · bob-cli-s9.14.1.4] Minute ticker done: one lifecycle-owned 60s timer (165-minute-ticker) with named subscriptions, shared now per tick, hidden docs own no timer, visibility/focus coalesced with 1s dedup, failure isolation and eligibility gates. Migrated lifecycle, stats, day-strip-config, ribbon (live-record eligibility), reading-board, notebook/projects/areas/album/bank rollovers, bank-badge/marks config, home-card, frees, keep-moving, gcal (visible-today eligibility), period-notes (once-per-day preserved), keep-inbox. Today/snooze focus handlers reconciled into ticker restoration. Tests: new test-ledger-tools-minute-ticker (11 pass: single timer, no hidden wakeups, one restoration, coalescing, already-current focus, removal, isolation, eligibility, unload/reload, midnight hide-before/show-after with exactly one period ensure, hidden-within-day snooze). Suites green: period-notes, day-ribbon, day-strip-plan-host, stats-block, reading-board, bank-badge-hosts, bank-marks, home-card, notebooks/projects/areas/albums/bank-data, frees, keep-moving, gcal, keep-inbox, day-strip, bundle budgets, startup smoke. build --check, validate-manifests, docs:inventory:check pass. bob plugins sync deployed bob-ledger-tools. No epic-symbols.

## Dependencies

- **Depends on:** [bob-cli-s9.14.1.3](bob-cli-s9.14.1.3.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.14.1.5](bob-cli-s9.14.1.5.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.14.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.14.1.4/README.md) | [bob-cli-s9.14.1.4](bob-cli-s9.14.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@0b56e74`](https://github.com/bobs-org/bob-plugins/commit/0b56e743e31905925ea3ec17fadc05bec7e9f234) | feat(ledger-tools): consolidate minute timers into lifecycle-owned ticker | [bob-cli-s9.14.1.4](bob-cli-s9.14.1.4.md) | 2026-12-02 00:43:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.14.1.4][1] | Verify phase completion before closing | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.14.1.4/README.md

<!-- sase:referenced-by:end -->
