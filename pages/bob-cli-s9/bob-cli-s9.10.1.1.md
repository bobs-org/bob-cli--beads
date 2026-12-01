# Bead: bob-cli-s9.10.1.1 — Recover the shared cache prerequisite and measure the remaining scans

[Bead Pages](../README.md) / [bob-cli-s9.10.1](bob-cli-s9.10.1.md) / bob-cli-s9.10.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.10.md) · **Assignee:** `bob-cli-s9.10.1.1` · **Size:** medium
**Created:** 2026-11-30 18:29:59 EST · **Closed:** 2026-11-30 20:46:22 EST
**Plan:** [202611/remaining\_note\_caches.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/remaining_note_caches.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:b3f9d617aa497d6ed39d5a7c | attached via sase artifact create --bead |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

core-ready: recover or verify the approved cache-core implementation, make its existing tests pass against current master, and establish optimized post-core scan baselines and a shared consumer-test harness before migrations start.

## Notes

[2026-12-01T01:45:54Z · bob-cli-s9.10.1.1] Implemented the approved Tasks fact cache, maintenance-lock write admission, hydration, and shared cache consumer harness. Focused suites passed: vault_cache (8), cache_write_admission (1), tasks_cache (3), tasks_parity (33), and real-vault diagnostic (1). docs-gen passed; strict site build and link checks pass. Optimized fixed-clock cold, warm, and bypass scans plus the command-to-phase map are in file:explicit:b3f9d617aa497d6ed39d5a7c.

[2026-12-01T01:45:59Z · bob-cli-s9.10.1.1] PROPOSED FOLLOW-UP: Clear clean-base verification failures — just check stops on unused BTreeSet in src/native/task_dependencies/moved_tests.rs:11, reproduced on 9ce353b8 (prior record bob-cli-sg.1 notes #1/#2); docs unit tests test_every_capture_token_has_a_literal_query_at_its_heading and test_readme_table_matches_original_contract_index_snapshot also fail on clean base (run 4bc30e0b622f98591bf4ba12f3d47d00), with no matching open task bead.

[2026-12-01T01:46:22Z · bob-cli-s9.10.1.1] Verified approved Tasks cache core and shared consumer tests; focused cache/parity suites pass. Recorded fixed-clock optimized cold, warm, and bypass scan results and phase ownership map in file:explicit:b3f9d617aa497d6ed39d5a7c. docs-gen, strict docs site and link checks pass; clean-base just check and two docs unit-test failures are recorded as proposed follow-up. No epic symbols remain.

## Dependencies

- **Blocks:** [bob-cli-s9.10.1.2](bob-cli-s9.10.1.2.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.10.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.1/README.md) | [bob-cli-s9.10.1.1](bob-cli-s9.10.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4585fac`](https://github.com/bobs-org/bob-cli/commit/4585fac7ccce54354ef23841d1256aac6ad3d91f) | feat(cache): add shared vault fact cache core | [bob-cli-s9.10.1.1](bob-cli-s9.10.1.1.md) | 2026-11-30 21:32:51 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.10.1.1][1] | Need the phase scope, design file, and notes before completing the assigned work | 3 |
| read-by | [agent:bob-cli-s9.10.1.3][2] | Need parent DECISIONS and prior phase close notes to check landed work | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.3/README.md

<!-- sase:referenced-by:end -->
