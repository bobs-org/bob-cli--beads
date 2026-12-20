# Bead: bob-cli-11c.8 — Undo and orphan cards

[Bead Pages](../README.md) / [bob-cli-11c](README.md) / bob-cli-11c.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9v.plan.md) · **Assignee:** `bob-cli-11c.8` · **Size:** small
**Created:** 2026-12-20 10:56:42 EST · **Closed:** 2026-12-20 16:56:52 EST
**Plan:** [202612/gcal\_private\_note\_editing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gcal_private_note_editing.md)

## Description

browse-undo-orphans: add single-step u undo through the guarded write path, a final orphans group with clear-only cards, and the full browse-walk docs.

## Notes

[2026-12-20T21:27:09Z · bob-cli-11c.8] PROPOSED FOLLOW-UP: Fix the static orphan clear hint for ineligible series masters — a transparent master ser with a series note printed bob gcal note -c -i ser, which exited 2 for the event scope. Build the hint from the stored key and scope including -s series. The browse card cleared and restored that exact series correctly.

[2026-12-20T21:27:16Z · bob-cli-11c.8] PROPOSED FOLLOW-UP: Distinguish malformed gog replies from confirmed absence in non-browse note lookups — is_not_found_error accepts bad_json, including a successful calendar event reply of {}. This can mislabel a live note as missing in the static catalog or allow one-shot by-key clear. Review the shared predicate and JSON compatibility separately.

[2026-12-20T21:56:52Z · bob-cli-11c.8] Verified single-step list undo restores the selected event or series, preserves review history after first-note undo, and refuses a newer identical record. Clear-only orphan cards use stored keys, support undo even with no rows, and skip malformed replies. All 125 focused tests passed, plus just docs-gen, just docs-check with the built BOB_BIN, just check (990940651e36526ab8986a2ccb4e781c, 16829 passed and 6 ignored), git diff --check, and no epic symbols. Manual fake-gog check confirmed a single warning and no card for an empty response.

## Dependencies

- **Depends on:** [bob-cli-11c.7](bob-cli-11c.7.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-11c.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11c.8/README.md) | [bob-cli-11c.8](bob-cli-11c.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`15cde8c`](https://github.com/bobs-org/bob-cli/commit/15cde8c110d9b038c02c7daa306ab6489ddbd292) | feat(gcal): undo private note changes and browse orphan notes | [bob-cli-11c.8](bob-cli-11c.8.md) | 2026-12-20 16:57:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11c.8][1] | Confirm phase-only follow-up notes and closure scope after manually checking the series orphan key | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11c.8/README.md

<!-- sase:referenced-by:end -->
