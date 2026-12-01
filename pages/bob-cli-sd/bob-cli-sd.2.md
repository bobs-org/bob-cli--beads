# Bead: bob-cli-sd.2 — Long-form close labels in Rust config and label surfaces

[Bead Pages](../README.md) / [bob-cli-sd](README.md) / bob-cli-sd.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ic](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ic.md) · **Assignee:** `bob-cli-sd.2` · **Size:** medium
**Created:** 2026-11-30 13:04:36 EST · **Closed:** 2026-11-30 13:57:49 EST
**Plan:** [202611/closing\_labels\_move\_dependents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/closing_labels_move_dependents.md)

## Description

config: parse string-or-mapping entries with dependents free|move, expose DependentsPolicy, and emit moves_dependents on relations list, capture-complete rows, and capture-parse spans, passing the config vectors.

## Notes

[2026-11-30T18:56:40Z · bob-cli-sd.2] PROPOSED FOLLOW-UP: Refresh or replace the stale docs README contract-table snapshot check — `just docs-check` passed lint/build/link/tutorial/media gates and 448 docs tests, but `test_readme_table_matches_original_contract_index_snapshot` failed (actual b312ee997621c35207ee87fef793c1b911cc5959ee1c56b0456df809bd187b55 vs pinned cdb8f61718143f1225f9b30927e8b6347fea00620b67f32a6be024ba1c9e3b2c). This phase did not change either `docs/README.md` or `tools/docs/tests/test_contracts.py`, so the same node reproduces on its clean base inputs; see previously closed bob-cli-hs, which tracked this test failure before it was triaged obsolete.

[2026-11-30T18:57:49Z · bob-cli-sd.2] Implemented string/mapping close-label parsing with DependentsPolicy, moves_dependents on relation-list/capture-complete/capture-parse surfaces, zsh and rename copy, and the authorized Task Relation glossary update. Verified all 17 config vectors, the full relation CLI group (288 passed), focused moving-label endpoint tests, docs-gen, fmt, and diff checks. just docs-check passed its build/link/tutorial/media stages and 448 tests but has the unchanged README contract-table hash test failure, recorded as a proposed follow-up citing bob-cli-hs.

## Dependencies

- **Depends on:** [bob-cli-sd.1](bob-cli-sd.1.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-sd.5](bob-cli-sd.5.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.2/README.md) | [bob-cli-sd.2](bob-cli-sd.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`aad4cf3`](https://github.com/bobs-org/bob-cli/commit/aad4cf3bf158e998fa13872ef286d51b4166f8fa) | feat(relations): support dependent-moving close labels | [bob-cli-sd.2](bob-cli-sd.2.md) | 2026-11-30 13:59:19 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sd.2][1] | Need the phase scope, notes, and design file before completing the assigned work | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.2/README.md

<!-- sase:referenced-by:end -->
