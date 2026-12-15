# Bead: bob-cli-wc.8.3 — record\_ref Return, group shape, and links copy contract (bob-cli)

[Bead Pages](../README.md) / [bob-cli-wc.8](bob-cli-wc.8.md) / bob-cli-wc.8.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wc.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.land.md) · **Assignee:** `bob-cli-wc.8.3` · **Size:** small
**Created:** 2026-12-09 19:32:12 EST · **Closed:** 2026-12-09 19:52:36 EST
**Plan:** [202612/record\_links\_landing\_fixes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_links_landing_fixes.md)

## Description

record-ref-contract-fixes: in bob-cli, stop the record_ref list from reselecting an already-complete +stem, send the record_ref walk group as a string plus group_key so older Mac apps decode the rows, add bob's links success copy to the JSON, and align the record_ref tip docs with the copy bob sends.

## Notes

[2026-12-10T00:52:23Z · bob-cli-wc.8.3--1] PROPOSED FOLLOW-UP: Repair the clean-base Rust build errors in src/native/books/maintenance.rs (missing book_stem argument and unavailable task_dependencies::parse_dependency_line path); these unchanged files block cargo test and prevent a current capture-complete binary for the required record_ref benchmark.

[2026-12-10T00:52:29Z · bob-cli-wc.8.3--1] Verification: fixed the phase-caused group serialization compile errors in capture_complete renderer/test. cargo fmt --all -- --check and git diff --check pass. Focused cargo test is blocked by unchanged books compile errors E0061 and E0425. just docs-check fails at docs/reference/json-outputs.md 6024/6000, covered by active bob-cli-s2 (also corroborated by bob-cli-wc.land). Post-change record_ref benchmark not run: the current build is blocked, and scripts/dev/bench_capture exposes no record_ref lane. sase bead epic-symbols bob-cli-wc.8.3 reports no leftovers. No Cargo version or CHANGELOG edits.

[2026-12-10T00:52:36Z · bob-cli-wc.8.3--1] Completed contract implementation and regression coverage. cargo fmt --all -- --check and git diff --check pass. just check and focused cargo test remain blocked by unchanged src/native/books errors E0061/E0425; docs-check reports the active bob-cli-s2 6024/6000 JSON reference budget issue. The phase-caused capture_complete compile errors were fixed. Record-ref post-change benchmark remains pending because the current binary cannot build and bench_capture has no record_ref lane. Epic-symbol audit is clear.

## Dependencies

- **Blocks:** [bob-cli-wc.8.4](bob-cli-wc.8.4.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wc.8.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.3.md) | [bob-cli-wc.8.3](bob-cli-wc.8.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ce4d19f`](https://github.com/bobs-org/bob-cli/commit/ce4d19f94bffbdc5b125a6bd68643f7a6585d0dd) | feat(capture): fix record\_ref completion contract | [bob-cli-wc.8.3](bob-cli-wc.8.3.md) | 2026-12-09 19:53:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.8.3--1][1] | Need phase scope, design, and prior work notes after monitored check | 3 |
| read-by | [agent:bob-cli-wc.8.5.land][2] | Need the child scope and notes for parent readiness recheck | 1 |
| read-by | [agent:bob-cli-wc.8.5.land--2][3] | Reread descendant notes for full nested closeout review | 1 |
| read-by | [agent:bob-cli-wc.8.5.land--3][3] | Re-read parent and sibling bead notes before deciding nested epic readiness | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.3.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.5.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.land.md

<!-- sase:referenced-by:end -->
