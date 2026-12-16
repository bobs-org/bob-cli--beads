# Bead: bob-cli-106.2 — task\_line\_tags Rust line contract and shared vectors

[Bead Pages](../README.md) / [bob-cli-106](README.md) / bob-cli-106.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6z.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6z.plan.md) · **Assignee:** `bob-cli-106.2` · **Size:** medium
**Created:** 2026-12-16 12:30:30 EST · **Closed:** 2026-12-16 13:16:15 EST
**Plan:** [202612/task\_card\_tags.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_card_tags.md)

## Description

line-contract: Add a pure Rust contract for catalog tags on one task line: read, apply, and refuse, plus a hide-ownership reader. It comes with tests/fixtures/task_line_tags/vectors.json, including a capture-parity class generated from the real capture writer.

## Notes

[2026-12-16T18:16:15Z · bob-cli-106.2] Implemented the Rust task-line tag reader/editor, project hide-ownership reader, and shared read/apply/refuse/hide_owner/capture_parity vectors. Verified cargo test task_line_tags --lib (7 passed), cargo fmt --all -- --check, git diff --check, and no epic-symbol leftovers.

## Dependencies

- **Blocks:** [bob-cli-106.4](bob-cli-106.4.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-106.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-106.2/README.md) | [bob-cli-106.2](bob-cli-106.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`1a8d761`](https://github.com/bobs-org/bob-cli/commit/1a8d76150e3b2c1ae0dc2b90e899039498e5c149) | feat(tasks): add task-line tag contract | [bob-cli-106.2](bob-cli-106.2.md) | 2026-12-16 13:17:39 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-104.5][1] | Identify any task or existing follow-up for the decisions.md drift on the clean tag-contract base before recording the 104.5 check result | 1 |
| read-by | [agent:bob-cli-106.2][2] | Need the phase scope, design, notes, and governing decisions before completing this assigned phase | 1 |
| read-by | [agent:bob-cli-106.5][3] | Check whether the earlier Rust line-contract phase explicitly covers Next and Blocked checkbox markers needed by this stage | 1 |
| read-by | [agent:bob-cli-106.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-106.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-106.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-106.land.md

<!-- sase:referenced-by:end -->
