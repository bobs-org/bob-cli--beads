# Bead: bob-cli-106.8 — Point capture's existing-task tag refusals at the card

[Bead Pages](../README.md) / [bob-cli-106](README.md) / bob-cli-106.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6z.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6z.plan.md) · **Assignee:** `bob-cli-106.8` · **Size:** small
**Created:** 2026-12-16 12:30:33 EST · **Closed:** 2026-12-16 16:15:54 EST
**Plan:** [202612/task\_card\_tags.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_card_tags.md)

## Description

teach-copy: Once the card ships, change capture's existing-task `%o:` refusal copy to point at the Task Card key. Update the `capture.tags` configuration row and the cross-references in the capture docs.

## Notes

[2026-12-16T21:15:54Z · bob-cli-106.8] Updated %o existing-task refusals, capture.tags docs, and capture cross-references to point at Task Card Tags via g; kept clock-tag refusal copy unchanged. Verified 42 focused library tests passed, CLI capture task-tag target pending.

[2026-12-16T21:17:07Z · bob-cli-106.8] Verification update: cargo test task_tags --lib passed (42 tests); cargo test --test cli capture::task_tags passed (14 tests). The close note's pending mention is superseded by these passing results.

## Dependencies

- **Depends on:** [bob-cli-106.7](bob-cli-106.7.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-106.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-106.8/README.md) | [bob-cli-106.8](bob-cli-106.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`a1b3c96`](https://github.com/bobs-org/bob-cli/commit/a1b3c963c598a97f23d6a6707bfbabf60b98cc0d) | fix(capture): point existing-task tag refusals at Task Card | [bob-cli-106.8](bob-cli-106.8.md) | 2026-12-16 16:18:28 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-106.7][1] | Check who owns the blocked follow-up phase | 1 |
| read-by | [agent:bob-cli-106.8][2] | Check prior phase notes before planning remaining work | 2 |
| read-by | [agent:bob-cli-106.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-106.7.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-106.8/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-106.land.md

<!-- sase:referenced-by:end -->
