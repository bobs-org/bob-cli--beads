# Bead: bob-cli-11c.6 — Stale-write guard, enriched scissors, truthful receipts

[Bead Pages](../README.md) / [bob-cli-11c](README.md) / bob-cli-11c.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9v.plan.md) · **Assignee:** `bob-cli-11c.6` · **Size:** medium
**Created:** 2026-12-20 10:56:40 EST · **Closed:** 2026-12-20 15:27:03 EST
**Plan:** [202612/gcal\_private\_note\_editing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gcal_private_note_editing.md)

## Description

edit-guards: refuse stale appends by comparing the seed snapshot before append, enrich the editor template below the unchanged scissors line, make clear and sync receipts truthful, and add the via journal field when that decision is yes.

## Notes

[2026-12-20T20:27:03Z · bob-cli-11c.6] Verified scope-specific compare and append under the existing maintenance lock, draft recovery in note and ack, same-second and clear races, sibling edits, sanitized editor context, keyed kept-bullet and retry receipts, and journal-only via values for note, ack, and JSON. The browse variant is ready for the next phase. just docs-gen and just docs-check passed (449 documentation tests passed, one optional font test skipped). just check passed via sase tool run 17410e2d12cd3429235d9939e569d9b6 (16,813 passed, 6 ignored), including JSON goldens and ack PTY restoration. No epic symbols remain.

## Dependencies

- **Depends on:** [bob-cli-11c.3](bob-cli-11c.3.md) ✓ · ⧖ 2026-12-20
- **Depends on:** [bob-cli-11c.5](bob-cli-11c.5.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [bob-cli-11c.7](bob-cli-11c.7.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-11c.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11c.6/README.md) | [bob-cli-11c.6](bob-cli-11c.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`959327b`](https://github.com/bobs-org/bob-cli/commit/959327b3bf3e504a8b70d233ad5c5a32c0438b8d) | fix(gcal): guard private note drafts and report what sync kept | [bob-cli-11c.6](bob-cli-11c.6.md) | 2026-12-20 15:28:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11c.6][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11c.6/README.md

<!-- sase:referenced-by:end -->
