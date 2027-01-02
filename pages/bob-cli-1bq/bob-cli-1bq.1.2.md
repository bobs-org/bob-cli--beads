# Bead: bob-cli-1bq.1.2 — The idea note type and its owner

[Bead Pages](../README.md) / [bob-cli-1bq.1](bob-cli-1bq.1.md) / bob-cli-1bq.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.plan.md) · **Assignee:** `bob-cli-1bq.1.2` · **Size:** medium
**Created:** 2026-12-31 13:25:45 EST · **Closed:** 2026-12-31 17:55:58 EST
**Plan:** [202612/idea\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/idea_notes.md)

## Description

pair: in bob-cli, recognise the idea_note type and key, add one shared owner lookup with test vectors, read per-note settings from the owner, and write the contract doc.

## Notes

[2026-12-31T22:55:58Z · bob-cli-1bq.1.2] Added frontmatter_is_idea_note and src/native/idea_notes: owner_of (idea note -> owner, by the idea note's own type and parent), idea_note_of (owner -> idea note, one link), and pairs (every pair, with stable problem codes). 18 shared cases in tests/fixtures/idea_notes/vectors.json pass against text and disk. Freshness reads task_refresh from the owner only. Tests prove home, root parent, clock, task type and Stats already resolve through parent:, and that an idea note has no Ready cap. idea_note is now a reserved record type name. Contract: docs/idea-notes.md. idea_note_of and pairs have no caller yet and carry allow(dead_code) outside tests; blocking, locate and mover should drop it when they use them. sase tool run check passed (ee684b68d6e06eabf9c83cadec58a4dc) and docs-check passed.

## Dependencies

- **Depends on:** [bob-cli-1bq.1.1](bob-cli-1bq.1.1.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [bob-cli-1bq.1.3](bob-cli-1bq.1.3.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [bob-cli-1bq.1.4](bob-cli-1bq.1.4.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [bob-cli-1bq.1.5](bob-cli-1bq.1.5.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [bob-cli-1bq.1.6](bob-cli-1bq.1.6.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1bq.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.2/README.md) | [bob-cli-1bq.1.2](bob-cli-1bq.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`7211db5`](https://github.com/bobs-org/bob-cli/commit/7211db53129deec3ded64027c727d53f84406753) | feat(idea-notes): recognize idea notes and look up their owner | [bob-cli-1bq.1.2](bob-cli-1bq.1.2.md) | 2026-12-31 17:57:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1bq.1.14][1] | See sibling phase notes before drilling | 1 |
| read-by | [agent:bob-cli-1bq.1.2][2] | Check for changes before closing | 2 |
| read-by | [agent:bob-cli-1bq.1.6][3] | See what the owner-lookup phase landed for the plugin twin | 1 |
| read-by | [agent:bob-cli-1bq.1.land][4] | Need the child scope and notes | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.14/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.1.land.md

<!-- sase:referenced-by:end -->
