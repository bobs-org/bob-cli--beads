# Bead: bob-cli-11c — Edit private event notes from bob gcal — slip guard, -e picker, browse walk

[Bead Pages](../README.md) / bob-cli-11c

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9v.plan.md) · **Assignee:** `bob-cli-11c.land`
**Created:** 2026-12-20 10:56:38 EST · **Closed:** 2026-12-20 17:43:45 EST
**Plan:** [202612/gcal\_private\_note\_editing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gcal_private_note_editing.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/gcal_private_note_editing.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gcal_private_note_editing.md

<!-- sase:links:end -->

## Description

Fixing or adding a private event note from `bob gcal` takes seconds on any eligible event — acked, noted, unacked, owned, or orphaned. A bare route word like `love` can no longer silently become a bullet, and every save says what the note actually did.

## Notes

[2026-12-20T22:08:23Z · bob-cli-11c.land] LAND TRIAGE (bob-cli-11c.land): Follow-up outcomes — (1) bob-cli-11c.1 #1 Mac Capture route_lookalike structured fix-it: filed as task bob-cli-11t (feature, large; planned out of scope, cross-repo JSON contract). (2) bob-cli-11c.8 #1 static orphan clear hint for series notes on ineligible masters: pre-existing (same out_of_scope Orphan construction at 12d879743^), filed as bob-cli-11r (bug, small). (3) bob-cli-11c.8 #2 is_not_found_error accepts bad_json: pre-existing predicate, filed as bob-cli-11s (bug, medium), related-linked to bob-cli-11r. (4) bob-cli-11c.7 #1 ack b history: DECLINED as a task because it is this epic's unfinished ack-keys work — ack.rs run_session's b only rposition()s earlier Pending cards, so a just-answered (Done) card can never be reopened to fix a slip, the first-card 'no previous card' message is missing, the Note teach line deviates from the planned dim '@route sets the root · -30 / +15 buffers · #off #on · anything else is a bullet', and the planned ack PTY tests (ESC [ A continues, lone Esc quits + termios, b + corrected n @love replaces the slip) were never added. Planned as a lander tale that also closes this epic. Integration: the 3 non-epic commits since the epic started (7b267c781 agents requests, d26dbba6b vault-sync emptied notes, 79ac8dafd task-tag docs) do not touch gcal; nothing to integrate. sase bead epic-symbols bob-cli-11c: none.

[2026-12-20T22:43:45Z · bob-cli-11c.land--code] The land agent checked phases .1–.8 against the approved plan and source. The landing commit “fix(gcal): let b reopen an answered ack card to fix its note” completes ack b history and reopening with the current saved note, per-card totals, the dim note hint, session help, docs, and piped and PTY regression tests. All 134 focused gcal_ack, gcal_ack_tty, and gcal_note_cli tests passed. just check passed (252731767ebbb3fce74872c3dcc01896, 16,838 passed, 6 ignored) and just docs-check passed. Verified series corrections, no extra Google fetch, NO_COLOR, and stale-write protection on a reopened card. The three non-epic commits since the epic started needed no integration. Follow-ups bob-cli-11r, bob-cli-11s, and bob-cli-11t were filed as recorded in LAND TRIAGE. sase bead epic-symbols bob-cli-11c found no entries.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-11c.1](bob-cli-11c.1.md) | Route-lookalike guard and the effect line | ✓ closed | medium | 2026-12-20 | 1 | 1 |
| [bob-cli-11c.2](bob-cli-11c.2.md) | Honest seeds, honest lists, honest orphans | ✓ closed | small | 2026-12-20 | 1 | 1 |
| [bob-cli-11c.3](bob-cli-11c.3.md) | bob gcal note -e with no selector opens a picker | ✓ closed | medium | 2026-12-20 | 1 | 1 |
| [bob-cli-11c.4](bob-cli-11c.4.md) | Ack session repairs | ✓ closed | small | 2026-12-20 | 1 | 1 |
| [bob-cli-11c.5](bob-cli-11c.5.md) | Shared session module, behavior-frozen | ✓ closed | medium | 2026-12-20 | 1 | 1 |
| [bob-cli-11c.6](bob-cli-11c.6.md) | Stale-write guard, enriched scissors, truthful receipts | ✓ closed | medium | 2026-12-20 | 1 | 1 |
| [bob-cli-11c.7](bob-cli-11c.7.md) | One card, two walks | ✓ closed | medium | 2026-12-20 | 1 | 1 |
| [bob-cli-11c.8](bob-cli-11c.8.md) | Undo and orphan cards | ✓ closed | small | 2026-12-20 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11c: Edit private event notes from bob gcal — slip guard, -e picker, browse walk [closed]"]
    n1["bob-cli-11c.1: Route-lookalike guard and the effect line [closed]"]
    n2["bob-cli-11c.2: Honest seeds, honest lists, honest orphans [closed]"]
    n3["bob-cli-11c.3: bob gcal note -e with no selector opens a picker [closed]"]
    n4["bob-cli-11c.4: Ack session repairs [closed]"]
    n5["bob-cli-11c.5: Shared session module, behavior-frozen [closed]"]
    n6["bob-cli-11c.6: Stale-write guard, enriched scissors, truthful receipts [closed]"]
    n7["bob-cli-11c.7: One card, two walks [closed]"]
    n8["bob-cli-11c.8: Undo and orphan cards [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n1 -.-> n3
    n1 -.-> n4
    n2 -.-> n3
    n3 -.-> n6
    n4 -.-> n5
    n5 -.-> n6
    n5 -.-> n7
    n6 -.-> n7
    n7 -.-> n8
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-11c.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11c.1/README.md) | [bob-cli-11c.1](bob-cli-11c.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-11c.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11c.2/README.md) | [bob-cli-11c.2](bob-cli-11c.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-11c.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11c.3.md) | [bob-cli-11c.3](bob-cli-11c.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-11c.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11c.4/README.md) | [bob-cli-11c.4](bob-cli-11c.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-11c.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11c.5/README.md) | [bob-cli-11c.5](bob-cli-11c.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-11c.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11c.6/README.md) | [bob-cli-11c.6](bob-cli-11c.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-11c.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11c.7/README.md) | [bob-cli-11c.7](bob-cli-11c.7.md) | 1 |
| [bbugyi200.apollo.bob-cli-11c.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11c.8/README.md) | [bob-cli-11c.8](bob-cli-11c.8.md) | 1 |
| [bbugyi200.apollo.bob-cli-11c.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11c.land.md) | [bob-cli-11c](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`12d8797`](https://github.com/bobs-org/bob-cli/commit/12d879743071a3ce1a467aa5f70682ccb8294a30) | feat(gcal-notes): enforce note-truth read/write semantics and noted-event counts | [bob-cli-11c.2](bob-cli-11c.2.md) | 2026-12-20 12:14:36 EST |
| bob-cli | [`65791d4`](https://github.com/bobs-org/bob-cli/commit/65791d448a95b130f829089fe161d80967d309e8) | feat(gcal): guard route-like private note text | [bob-cli-11c.1](bob-cli-11c.1.md) | 2026-12-20 12:30:42 EST |
| bob-cli | [`f7a3798`](https://github.com/bobs-org/bob-cli/commit/f7a3798dc2059bf289e59219b3eaf7a7909e52f7) | fix(gcal): repair ack session navigation keys | [bob-cli-11c.4](bob-cli-11c.4.md) | 2026-12-20 12:40:41 EST |
| bob-cli | [`3cdda7c`](https://github.com/bobs-org/bob-cli/commit/3cdda7cd4be99459cdd97fa642f52d5ada417867) | refactor(gcal): extract shared session module from ack | [bob-cli-11c.5](bob-cli-11c.5.md) | 2026-12-20 14:05:11 EST |
| bob-cli | [`d1cc9b8`](https://github.com/bobs-org/bob-cli/commit/d1cc9b86f79d9050137fe43230c03b5147f1aec6) | feat(gcal): open a TTY picker for bob gcal note -e | [bob-cli-11c.3](bob-cli-11c.3.md) | 2026-12-20 14:45:41 EST |
| bob-cli | [`959327b`](https://github.com/bobs-org/bob-cli/commit/959327b3bf3e504a8b70d233ad5c5a32c0438b8d) | fix(gcal): guard private note drafts and report what sync kept | [bob-cli-11c.6](bob-cli-11c.6.md) | 2026-12-20 15:28:15 EST |
| bob-cli | [`b32cd7c`](https://github.com/bobs-org/bob-cli/commit/b32cd7cc9bc1766948a5e6b230d47df9644bfd37) | feat(gcal): browse and edit private notes on event cards | [bob-cli-11c.7](bob-cli-11c.7.md) | 2026-12-20 16:08:55 EST |
| bob-cli | [`15cde8c`](https://github.com/bobs-org/bob-cli/commit/15cde8c110d9b038c02c7daa306ab6489ddbd292) | feat(gcal): undo private note changes and browse orphan notes | [bob-cli-11c.8](bob-cli-11c.8.md) | 2026-12-20 16:57:58 EST |
| bob-cli | [`12682e3`](https://github.com/bobs-org/bob-cli/commit/12682e39a40b907fd6a17181406385dbde64318b) | fix(gcal): let b reopen an answered ack card to fix its note | [bob-cli-11c](README.md) | 2026-12-20 17:45:38 EST |
| bob-cli--plans | [`bob-cli--plans@1e5d02c`](https://github.com/bobs-org/bob-cli--plans/commit/1e5d02cefeb064109a6d2b7ae4b220f37216ac93) | docs(plans): mark the private event note editing epic done | [bob-cli-11c](README.md) | 2026-12-20 17:46:28 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11c.2][1] | parent epic scope | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11c.2/README.md

<!-- sase:referenced-by:end -->
