# Bead: bob-cli-104.9 — Make the ranker CPU seam and dependency-stage growth gates deterministic

[Bead Pages](../README.md) / [bob-cli-104](README.md) / bob-cli-104.9

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.61.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.61.plan.md) · **Assignee:** `bob-cli-104.9` · **Size:** medium
**Created:** 2026-12-16 09:14:43 EST
**Plan:** [202612/ranked\_beads\_fix\_train.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ranked_beads_fix_train.md)

## Description

plugin-perf-gates: add one shared warm-up and best-of-N measurement policy to the bob-plugins perf helpers, make the ranker CPU test thread-CPU-aware, and fix the 200/400/1000 growth sampler without raising budgets (bob-cli-3w, bob-cli-m1).

## Dependencies

- **Blocks:** [bob-cli-104.10](bob-cli-104.10.md) ◐ · ⧖ 2026-12-16
- **Depends on:** [bob-cli-104.8](bob-cli-104.8.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-104.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-104.9.md) | [bob-cli-104.9](bob-cli-104.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@4416145`](https://github.com/bobs-org/bob-plugins/commit/4416145710717e5eb5e062a150e5e068628de39b) | test(perf): stabilize dependency-stage timing gates | [bob-cli-104.9](bob-cli-104.9.md) | 2026-12-16 16:56:19 EST |
