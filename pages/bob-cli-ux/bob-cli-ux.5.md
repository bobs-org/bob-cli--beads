# Bead: bob-cli-ux.5 — Rust cancel writers settle projects

[Bead Pages](../README.md) / [bob-cli-ux](README.md) / bob-cli-ux.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kg](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kg.md) · **Assignee:** `bob-cli-ux.5` · **Size:** medium
**Created:** 2026-12-06 09:02:26 EST · **Closed:** 2026-12-06 12:32:51 EST
**Plan:** [202612/project\_cancel\_takes\_its\_work.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/project_cancel_takes_its_work.md)

## Description

writers: Stop recovering residents when a project is canceled (flip the locked tests). Capture cancel labels, capture offer verdicts, and bob task relate settle project lifecycles after they commit. bob task merge refuses a ^prj that still has open work. The ^prj cancel copy changes from 'stay open' to 'takes … with it', and the offer_close vectors move to match. This is a ! break.

## Notes

[2026-12-06T17:32:51Z · bob-cli-ux.5] Implemented project cancellation copy and lifecycle settling across capture relation cancels, offer verdicts, and task relate; removed project-resident recovery before the cascade; guarded project task merge while open work remains; recorded the authorized project-cancel decision. Verified cargo check --tests, focused cancellation/recovery and offer-vector unit tests, capture and task-relate CLI integration tests, cargo fmt check, git diff --check, and just docs-check (449 passed, 1 skipped). epic-symbols reported no leftovers.

## Dependencies

- **Depends on:** [bob-cli-ux.2](bob-cli-ux.2.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-ux.8](bob-cli-ux.8.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-ux.9](bob-cli-ux.9.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-ux.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.5/README.md) | [bob-cli-ux.5](bob-cli-ux.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`55c2f49`](https://github.com/bobs-org/bob-cli/commit/55c2f49f6a8bd460238c685a3b91e840cb7d8f35) | feat!: make project cancellation take its work | [bob-cli-ux.5](bob-cli-ux.5.md) | 2026-12-06 12:34:13 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ux.5][1] | Reconfirm the approved decision rationale and phase scope for the authorized project-cancel record | 2 |
| read-by | [agent:bob-cli-ux.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.land/README.md

<!-- sase:referenced-by:end -->
