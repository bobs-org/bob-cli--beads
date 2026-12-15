# Bead: bob-cli-y6.11 — Plugin writers stamp witnessed births and closes

[Bead Pages](../README.md) / [bob-cli-y6](README.md) / bob-cli-y6.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6r.plan.md) · **Assignee:** `bob-cli-y6.11` · **Size:** large
**Created:** 2026-12-14 20:23:42 EST · **Closed:** 2026-12-15 02:47:32 EST
**Plan:** [202612/task\_birth\_close\_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_birth_close_minutes.md)

## Description

js-instant-writers: apply the same witness rule to every bob-plugins birth and close writer, including Bob gestures that delegate the close to the Tasks command, then deploy with `bob plugins sync`.

## Notes

[2026-12-15T07:47:52Z · bob-cli-y6.11.1.land] Verified by the bob-cli-y6.11.1 land agent: child epic bob-cli-y6.11.1 completed this phase's js-instant-writers scope. Every bob-plugins birth writer (O, promote, the #task snippet, Task Split and req carry, project seed) and close writer (cycler local fallback and transcluded closes, completeTaskLineText, offer close, relation complete, the nav cancel batch with every caller, Tasks-command closes) applies the witness rule through the bob-ledger-tools taskInstants placer. Gates at bob-plugins be303867: npm test exit 0 (12405/0, perf 48/48 incl. bundle budgets), docs:check and bob-cli just docs-check pass. Shared vectors are byte-identical to bob-cli master. DEPLOY: athena's ~/bob bundles for task-status-cycler, bob-navigation-hotkeys, and bob-ledger-tools are byte-identical to HEAD. STILL NEED 'bob plugins sync': apollo (cycler/ledger-tools at 42810051, nav at 22e43ec8) and the Mac (all three at 15221d09). FOLLOW-UPS carried for the bob-cli-y6 land agent: filed bob-cli-ye (same-note Task Split rollback, pre-existing bug). Three DISCOVERED ISSUE notes are on bob-cli-y6: Rust/JS strip-on-every-set parity for closed_at plus a shared minute fixture (y6.10); promote staying date-only beside an existing Tasks field; per-row clock sampling in counted closes. Two were declined: the docs-page trim and the intentional fixture-README provenance drift. Full reasons are in the bob-cli-y6.11.1 close note.

## Dependencies

- **Depends on:** [bob-cli-y6.1](bob-cli-y6.1.md) ✓ · ⧖ 2026-12-14
- **Blocks:** [bob-cli-y6.12](bob-cli-y6.12.md) ✓ · ⧖ 2026-12-14
- **Depends on:** [bob-cli-y6.3](bob-cli-y6.3.md) ✓ · ⧖ 2026-12-14
- **Depends on:** [bob-cli-y6.8](bob-cli-y6.8.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.11.md) | [bob-cli-y6.11](bob-cli-y6.11.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.11.1.land][1] | Confirm the parent phase closed and see its close note | 2 |
| read-by | [agent:bob-cli-y6.9.1.2][2] | Check whether js-instant-writers is closed for the SP70+ follow-up | 1 |
| read-by | [agent:bob-cli-y6.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md

<!-- sase:referenced-by:end -->
