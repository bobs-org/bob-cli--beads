# Bead: bob-cli-we.2 — Route-scope config, parse span, and unresolved-scope refusal

[Bead Pages](../README.md) / [bob-cli-we](README.md) / bob-cli-we.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8u.plan` · **Assignee:** `bob-cli-we.2` · **Size:** medium
**Created:** 2026-12-09 15:39:00 EST · **Closed:** 2026-12-09 21:08:06 EST
**Plan:** [202612/capture\_digit\_route\_scopes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_digit_route_scopes.md)

## Description

scope-grammar: bob-cli config loader for capture.route_scopes and route_scope_expand, route_scope parse span with needs route, zero-write refusal, grammar 46, docs and bench.

## Notes

[2026-12-10T02:05:51Z · bob-cli-we.2--d] Verification complete. `cargo fmt --all --check`, `cargo test --lib route_scope` (6 passed), `cargo test --test cli route_scope` (2 passed), `just docs-gen`, and `just docs-check` all passed. `docs/reference/json-outputs.md` is now 5,997 words (the prior docs-check found 6,013). Parse-plain comparison command, run with `--runs 5 --warmup 1 --json`: `BOB_DIR=/home/bryan/bob scripts/dev/bench_capture --bob "$PWD/target/route-scope-baseline-target/debug/bob" --bob "/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws16-261209_164751/debug/bob" --only parse-plain --runs 5 --warmup 1 --json`. Five-run baseline/current median_ms: 50.809 / 40.833; stdout_bytes: 178 / 178; row_count: 0 / 0. Final 9-run comparison command: `BOB_DIR=/home/bryan/bob scripts/dev/bench_capture --bob "$PWD/target/route-scope-baseline-target/debug/bob" --bob "/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws16-261209_164751/debug/bob" --only parse-plain --runs 9 --warmup 2 --json`. Nine-run baseline/current median_ms: 42.644 / 48.263 (13.18% regression, within 20%); stdout_bytes: 178 / 178; row_count: 0 / 0. All required checks and latency criteria pass.

[2026-12-10T02:08:06Z · bob-cli-we.2--d] Closed by explicit `sase stitch create -B close` after create_commit landed aaaf04e8 ("docs(scope): sync route-scope JSON output references"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-we.2` if more work remains.

## Dependencies

- **Blocks:** [bob-cli-we.3](bob-cli-we.3.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-we.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-we.2.md) | [bob-cli-we.2](bob-cli-we.2.md) | 9 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2aec368`](https://github.com/bobs-org/bob-cli/commit/2aec368bf4d038f13f4a280cfe0c62cce0776206) | feat(capture)!: add configured route-scope parsing | [bob-cli-we.2](bob-cli-we.2.md) | 2026-12-09 16:14:57 EST |
| bob-cli | [`91b45e4`](https://github.com/bobs-org/bob-cli/commit/91b45e46d14790b09147f8c46e822a91761e37c9) | fix(capture): restore route-scope compilation | [bob-cli-we.2](bob-cli-we.2.md) | 2026-12-09 16:41:20 EST |
| bob-cli | [`f22e313`](https://github.com/bobs-org/bob-cli/commit/f22e313950e6f7698c89b306026d21bab43852dc) | docs(capture): fit route-scope references within budget | [bob-cli-we.2](bob-cli-we.2.md) | 2026-12-09 18:23:39 EST |
| bob-cli | [`4fa4c4c`](https://github.com/bobs-org/bob-cli/commit/4fa4c4c70ee82f8081cd7e6b924580e398a8daf5) | perf(capture): skip redundant route-scope parsing | [bob-cli-we.2](bob-cli-we.2.md) | 2026-12-09 19:02:54 EST |
| bob-cli | [`7e1b3b6`](https://github.com/bobs-org/bob-cli/commit/7e1b3b686ee1a730c00561b2e4cee659df932d25) | docs(json): fit outputs reference word cap | [bob-cli-we.2](bob-cli-we.2.md) | 2026-12-09 19:25:59 EST |
| bob-cli | [`8fa3a80`](https://github.com/bobs-org/bob-cli/commit/8fa3a8027ac1af391b3d9c6c4bb8eff1b7cd821f) | docs(search): align smoke query with capture example | [bob-cli-we.2](bob-cli-we.2.md) | 2026-12-09 19:48:28 EST |
| bob-cli | [`629b409`](https://github.com/bobs-org/bob-cli/commit/629b409e30f732e5dfc746795c45f441a825a22f) | docs(capture): align route token search coverage | [bob-cli-we.2](bob-cli-we.2.md) | 2026-12-09 20:10:29 EST |
| bob-cli | [`ea5fe82`](https://github.com/bobs-org/bob-cli/commit/ea5fe820783f6f2e176514eee0af98be067193bb) | test(capture): expect current route scope grammar | [bob-cli-we.2](bob-cli-we.2.md) | 2026-12-09 20:35:09 EST |
| bob-cli | [`aaaf04e`](https://github.com/bobs-org/bob-cli/commit/aaaf04e8f6067654b5c82ae75e264c895b592a91) | docs(scope): sync route-scope JSON output references | [bob-cli-we.2](bob-cli-we.2.md) | 2026-12-09 21:07:33 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1lr--7][1] | Check route-scope config and parse documentation scope against the configuration reference overage | 1 |
| read-by | [agent:bob-cli-we.2--1][2] | Need the phase scope, design file, decisions, and previous notes to continue assigned work | 2 |
| read-by | [agent:bob-cli-we.2--3][2] | Confirm assigned epic scope and its completion criteria before marking route-scope work complete | 1 |
| read-by | [agent:bob-cli-we.2--6][2] | Need the assigned epic phase scope and status before completing its verification | 1 |
| read-by | [agent:bob-cli-we.2--8][2] | Review phase scope and existing verification requirements | 1 |
| read-by | [agent:bob-cli-we.2--9][2] | Need the phase record and verification notes before deciding closure | 2 |
| read-by | [agent:bob-cli-we.2--a][2] | Review the route-scope phase acceptance criteria and record verified results | 1 |
| read-by | [agent:bob-cli-we.2--b][2] | Need the assigned route-scope phase status and notes before its final verification | 1 |
| read-by | [agent:bob-cli-we.2--c][2] | Need the assigned phase's scope and completion criteria while rerunning route-scope verification | 1 |
| read-by | [agent:bob-cli-we.2--d][2] | Need the phase scope and current notes before recording verification evidence | 2 |
| read-by | [agent:bob-cli-we.5][3] | Find the grammar revision shipped and span shape | 2 |
| read-by | [agent:bob-cli-we.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1lr.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-we.2.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-we.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-we.land/README.md

<!-- sase:referenced-by:end -->
