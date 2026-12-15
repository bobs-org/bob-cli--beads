# Bead: bob-cli-3n.1 — Dependency-line contract doc and conformance vectors

[Bead Pages](../README.md) / [bob-cli-3n](README.md) / bob-cli-3n.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0vl](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0vl.md) · **Assignee:** `bob-cli-3n.1` · **Size:** medium
**Created:** 2026-10-02 16:54:34 EDT · **Closed:** 2026-10-02 17:33:48 EDT
**Plan:** [202610/task\_dep\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/task_dep_links.md)

## Description

contract: write docs/task-dependencies.md (grammar, identity, R1-R10 reconciliation, semantics, stage, chips, nav api v1, legacy window) with DP/DW/DR/DK/DC vectors, and pin DK ranking vectors against the capture ranker in Rust.

## Notes

[2026-10-02T21:33:43Z · bob-cli-3n.1] PROPOSED FOLLOW-UP: cross-check docs/task-dependencies.md against the research report once the sidecar checkout resolves (artifact read returned missing), and fold in any ADJ-1..ADJ-10 detail the plan summary omitted

[2026-10-02T21:33:48Z · bob-cli-3n.1] Wrote docs/task-dependencies.md (grammar, identity, R1-R10, semantics, stage, chips, gestures, api v1, legacy window; DP23/DW19/DR22/DK8/DC12 vectors), linked from docs/README, README, and task-status-hooks Derived Blocked. Pinned DK vectors in ranker_passes_the_dependency_contract_dk_vectors. just all passes; no epic-symbol leftovers.

## Dependencies

- **Blocks:** [bob-cli-3n.2](bob-cli-3n.2.md) ✓ · ⧖ 2026-10-02
- **Blocks:** [bob-cli-3n.4](bob-cli-3n.4.md) ✓ · ⧖ 2026-10-02
- **Blocks:** [bob-cli-3n.5](bob-cli-3n.5.md) ✓ · ⧖ 2026-10-02
- **Blocks:** [bob-cli-3n.6](bob-cli-3n.6.md) ✓ · ⧖ 2026-10-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-3n.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-3n.1/README.md) | [bob-cli-3n.1](bob-cli-3n.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f4b0d12`](https://github.com/bobs-org/bob-cli/commit/f4b0d12b447f43bdceb6844ed1229fda6e4fd20a) | docs(tasks): document task dependency contract with DK vector coverage | [bob-cli-3n.1](bob-cli-3n.1.md) | 2026-10-02 17:35:53 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-3n.1][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-3n.1/README.md

<!-- sase:referenced-by:end -->
