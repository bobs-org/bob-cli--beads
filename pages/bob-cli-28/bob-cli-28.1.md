# Bead: bob-cli-28.1 — Solo Pomodoro-link grammar and atomic execution

[Bead Pages](../README.md) / [bob-cli-28](README.md) / bob-cli-28.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0t3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0t3.md) · **Assignee:** `bob-cli-28.1` · **Size:** medium
**Created:** 2026-09-27 10:38:09 EDT · **Closed:** 2026-09-27 11:12:27 EDT
**Plan:** [202609/active\_task\_link.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202609/active_task_link.md)

## Description

link-core: add the shared `@`/`^` solo grammar, the keep/move/insert Task Link planner with queue-respecting start, the `pomodoro_link` JSON kind and human output, and CLI integration tests.

## Notes

[2026-09-27T15:12:27Z · bob-cli-28.1] link-core done: solo @/^ grammar with shared parser, queue-respecting ledger planner with in-place start, pomodoro_link JSON/human output; verified cargo test --lib (903 pass), cargo test --test cli (485 pass incl new solo grammar test), cargo clippy clean, cargo fmt clean; updated 2 stale unit tests for new solo-link contract

## Dependencies

- **Blocks:** [bob-cli-28.2](bob-cli-28.2.md) ✓ · ⧖ 2026-09-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-28.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-28.1/README.md) | [bob-cli-28.1](bob-cli-28.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`22abed4`](https://github.com/bobs-org/bob-cli/commit/22abed47e7e882182f8b544333cf45a3a43d5da9) | feat(capture): solo Pomodoro-link grammar and atomic execution | [bob-cli-28.1](bob-cli-28.1.md) | 2026-09-27 11:17:29 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-28.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-2s.land][2] | Need the phase that introduced the duplicate Clippy failure | 1 |
| read-by | [agent:bob-cli-55.land][3] | Confirm the causal phase for the clippy follow-ups proposed by bob-cli-55.1 and bob-cli-55.3 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-28.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-2s.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-55.land/README.md

<!-- sase:referenced-by:end -->
