# Bead: bob-cli-s9.19.7.3.1.2 — Let cold indexing start bursts again and fix any coordinator-caused excess

[Bead Pages](../README.md) / [bob-cli-s9.19.7.3.1](bob-cli-s9.19.7.3.1.md) / bob-cli-s9.19.7.3.1.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.19.7.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.md) · **Assignee:** `bob-cli-s9.19.7.3.1.2` · **Size:** medium
**Created:** 2026-12-05 12:22:19 EST
**Plan:** [202612/burst\_index\_tail\_acceptance.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/burst_index_tail_acceptance.md)

## Description

cold-index-coalescing: in bob-plugins bob-ledger-tools, revert the activationAllowed gating (or apply the fixed_70s fix), fix every surviving coordinator-caused bucket excess with tests, keep relation-index reads exact, deploy, and post a passing 2+2 paired diagnostic at the decided window.

## Dependencies

- **Depends on:** [bob-cli-s9.19.7.3.1.1](bob-cli-s9.19.7.3.1.1.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-s9.19.7.3.1.3](bob-cli-s9.19.7.3.1.3.md) ◐ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.7.3.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.1.2.md) | [bob-cli-s9.19.7.3.1.2](bob-cli-s9.19.7.3.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@b0157f3`](https://github.com/bobs-org/bob-plugins/commit/b0157f3d93df5493848bb6e55ae2a62556ab0423) | fix(bob-ledger-tools): let cold-index metadata start refresh bursts again | [bob-cli-s9.19.7.3.1.2](bob-cli-s9.19.7.3.1.2.md) | 2026-12-05 16:47:40 EST |
