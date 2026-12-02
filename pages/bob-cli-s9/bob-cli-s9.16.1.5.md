# Bead: bob-cli-s9.16.1.5 — Reuse freshness evaluation for unchanged notes

[Bead Pages](../README.md) / [bob-cli-s9.16.1](bob-cli-s9.16.1.md) / bob-cli-s9.16.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.16](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.16.md) · **Assignee:** `bob-cli-s9.16.1.5` · **Size:** medium
**Created:** 2026-12-01 16:45:28 EST · **Closed:** 2026-12-01 20:52:45 EST
**Plan:** [202612/dependency\_gestures\_incremental\_freshness.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/dependency_gestures_incremental_freshness.md)

## Description

freshness: retain per-note rows and evaluated results, invalidate changed inputs and affected dependents, and reuse evaluations in queue, count, and lint projections.

## Notes

[2026-12-02T01:52:27Z · bob-cli-s9.16.1.5] PROPOSED FOLLOW-UP: Full npm test flake in scripts/test-navigation-dependencies-stage-entry-and-view.cjs "ranker cpu clock charges cpu work, not descheduling" (50ms parked sleep charged 21.44ms CPU vs 16ms budget) — already tracked by bob-cli-3w; isolated rerun passed 28/28; this phase did not touch the ranker.

[2026-12-02T01:52:45Z · bob-cli-s9.16.1.5] Verified incremental freshness reuse in bob-plugins: per-note signature cache reuses unchanged notes; same-array gen bump is 0 adapt/eval; one-note change on 20x20 fixture is 20/20; reverse-dep invalidation covers unchanged dependents; queue/counts/lints 4th-arg evals match full rebuild; vault rename/frontmatter/config/midnight rebuild as specified. npm run build, npm run validate, freshness incremental+namespace+queue tests 30/30, benchmark first-use 160/repeat 0/oneNoteChanges<=80. Deployed via bob plugins sync --no-pull -p bob-ledger-tools (no -F) after fast-forwarding to origin 2381330d so the vault stamp matched landed d9f08fb5. Full npm test 10914 pass / 1 fail is the known bob-cli-3w ranker cpu-clock flake under load; isolated rerun passed. No leftover --epic-symbol entries.

## Dependencies

- **Depends on:** [bob-cli-s9.16.1.1](bob-cli-s9.16.1.1.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.16.1.6](bob-cli-s9.16.1.6.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.16.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.16.1.5/README.md) | [bob-cli-s9.16.1.5](bob-cli-s9.16.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@4e45d0c`](https://github.com/bobs-org/bob-plugins/commit/4e45d0c5133f80ab77a5f0be74ffd90650280206) | feat(ledger-tools): reuse freshness evals for unchanged notes | [bob-cli-s9.16.1.5](bob-cli-s9.16.1.5.md) | 2026-12-01 20:54:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.16.1.5][1] | Confirm phase stayed closed after finalizer keep on linked repo | 6 |
| read-by | [agent:bob-cli-s9.16.1.6--1][2] | Need freshness phase notes on reuse evidence | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.16.1.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.16.1.6.md

<!-- sase:referenced-by:end -->
