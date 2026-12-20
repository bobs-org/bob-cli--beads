# Bead: bob-cli-11c.7 — One card, two walks

[Bead Pages](../README.md) / [bob-cli-11c](README.md) / bob-cli-11c.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9v.plan.md) · **Assignee:** `bob-cli-11c.7` · **Size:** medium
**Created:** 2026-12-20 10:56:41 EST · **Closed:** 2026-12-20 16:07:44 EST
**Plan:** [202612/gcal\_private\_note\_editing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gcal_private_note_editing.md)

## Description

browse-walk: turn the -e picker list into a browse walk whose raw-key card layer reuses the shared ack card plus a note block, with e/n/c/S/a/A/o/j/k/back/help keys and an effect line then a refreshed list after each write.

## Notes

[2026-12-20T20:43:35Z · bob-cli-11c.7] PROPOSED FOLLOW-UP: Revisit ack-session b history from bob-cli-11c.4 — in ack.rs run_session, b only looks for earlier Pending cards while a successful answer marks a card Done. The planned correction of a just-saved note and the first-card hint are still missing. Add a PTY regression for the ack walk. The browse walk uses j/k over the filtered list independently.

[2026-12-20T21:07:44Z · bob-cli-11c.7] Implemented the raw-key card layer for bob gcal note -e with shared prompts, guarded writes, scoped append and clear, acknowledgement, adoption, link opening, navigation and help. Each write shows a receipt and refreshes the filtered catalog from cached events. Verified browse provenance, single calendar fetch, recurring and same-title identity, stale drafts, conflicting routes, PTY arrows, Esc and Ctrl-C restoration. just docs-gen and just docs-check passed (449 passed, 1 optional skip), just check passed (16,822 passed, 6 ignored, 0 failed, run 862cd7a6c9f03a06a671eeb2c33cbec8), git diff --check passed, no epic symbols.

## Dependencies

- **Depends on:** [bob-cli-11c.5](bob-cli-11c.5.md) ✓ · ⧖ 2026-12-20
- **Depends on:** [bob-cli-11c.6](bob-cli-11c.6.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [bob-cli-11c.8](bob-cli-11c.8.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-11c.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11c.7/README.md) | [bob-cli-11c.7](bob-cli-11c.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b32cd7c`](https://github.com/bobs-org/bob-cli/commit/b32cd7cc9bc1766948a5e6b230d47df9644bfd37) | feat(gcal): browse and edit private notes on event cards | [bob-cli-11c.7](bob-cli-11c.7.md) | 2026-12-20 16:08:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11c.7][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11c.7/README.md

<!-- sase:referenced-by:end -->
