# Bead: bob-cli-109.1.1.2 — Give one completed identity a separate retirement destination

[Bead Pages](../README.md) / [bob-cli-109.1.1](bob-cli-109.1.1.md) / bob-cli-109.1.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-109.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.1.md) · **Assignee:** `bob-cli-109.1.1.2` · **Size:** medium
**Created:** 2026-12-16 16:06:57 EST · **Closed:** 2026-12-16 20:00:11 EST
**Plan:** [202612/took\_record\_engine.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/took_record_engine.md)

## Description

retirement: extend scoped retirement and its structural planner to return one marked subtree for a fresh row or consume it for zero. Prove unchanged ordinary retirement and reconcile.

## Notes

[2026-12-17T01:00:11Z · bob-cli-109.1.1.2--1] Verified: cargo fmt clean, just-check clippy gate exit 0, cargo check --tests clean. Focused suites on final binary: took 11/11, task_complete 280/280, task_status_hooks 196/196; full lib suite 10220 passed 0 failed (slow worker test confirmed ok in isolation). Fixed 5 never-green issues blocking the gate: 3 clippy/E0382 compile errors in took.rs/tests.rs, fail-closed guard in structure.rs (selected identity now excluded from ordinary fallback on refusal too, per the code comment), and 3 fixture typos in eligibility.json (two source_line off-by-ones, one wrong task_path). No --epic-symbol leftovers.

## Dependencies

- **Blocks:** [bob-cli-109.1.1.4](bob-cli-109.1.1.4.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-109.1.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.1.1.2.md) | [bob-cli-109.1.1.2](bob-cli-109.1.1.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`055ff47`](https://github.com/bobs-org/bob-cli/commit/055ff47cc616240001c39c3533f4d335d943db90) | feat(took): give one completed identity a separate retirement destination | [bob-cli-109.1.1.2](bob-cli-109.1.1.2.md) | 2026-12-16 16:55:53 EST |
| bob-cli | [`cd7d3a9`](https://github.com/bobs-org/bob-cli/commit/cd7d3a9bb0a38078b8ac72c4217e5388b6423258) | fix(took): repair gate-blocking errors and fail-closed retirement gaps | [bob-cli-109.1.1.2](bob-cli-109.1.1.2.md) | 2026-12-16 20:29:33 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-109.1.1.2--1][1] | Need phase scope and design file for verify/close | 1 |
| read-by | [agent:bob-cli-109.1.1.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-109.1.1.land--5][3] | Recheck closed retirement phase and drift before landing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.1.1.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.1.1.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.1.1.land.md

<!-- sase:referenced-by:end -->
