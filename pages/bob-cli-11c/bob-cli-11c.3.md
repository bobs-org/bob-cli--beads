# Bead: bob-cli-11c.3 — bob gcal note -e with no selector opens a picker

[Bead Pages](../README.md) / [bob-cli-11c](README.md) / bob-cli-11c.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9v.plan.md) · **Assignee:** `bob-cli-11c.3` · **Size:** medium
**Created:** 2026-12-20 10:56:39 EST · **Closed:** 2026-12-20 13:30:35 EST
**Plan:** [202612/gcal\_private\_note\_editing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gcal_private_note_editing.md)

## Description

edit-picker: on a TTY, -e without QUERY/-i/URL opens a day-grouped numbered picker (cooked input, identity carried to the writer, scope ruling 5), fixes the wrong-occurrence and EOF-chooses-row-1 bugs, adds unchanged/emptied-note editor guards, and adds discovery hints, help, and docs.

## Notes

[2026-12-20T18:30:35Z · bob-cli-11c.3] TTY bob gcal note -e with no selector opens a day-grouped cooked picker (today + next 6 days, Later notes, -D/-a/-C); identity and ruling-5 scope go to present_candidate; QUERY -e prefers query-matching occurrences; picker q/EOF exit 0; group/scope EOF cancels; unchanged/empty editor guards; off-TTY picker hint; -e -l usage; catalog and empty-ack discovery; help and docs. Verified cargo test --test gcal_note_cli (55) --test gcal_ack (40) --lib (10537); just docs-gen; just docs-check; cargo fmt; cargo clippy with the just check gates.

## Dependencies

- **Depends on:** [bob-cli-11c.1](bob-cli-11c.1.md) ✓ · ⧖ 2026-12-20
- **Depends on:** [bob-cli-11c.2](bob-cli-11c.2.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [bob-cli-11c.6](bob-cli-11c.6.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-11c.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11c.3.md) | [bob-cli-11c.3](bob-cli-11c.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d1cc9b8`](https://github.com/bobs-org/bob-cli/commit/d1cc9b86f79d9050137fe43230c03b5147f1aec6) | feat(gcal): open a TTY picker for bob gcal note -e | [bob-cli-11c.3](bob-cli-11c.3.md) | 2026-12-20 14:45:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11c.3--2][1] | Need status and close-policy before submitting host completion for this assigned bead | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11c.3.md

<!-- sase:referenced-by:end -->
