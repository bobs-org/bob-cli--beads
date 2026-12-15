# Bead: bob-cli-v0 — GapNoteModal opened by {date,pin} shows today-only x=~HHMM fill on past days and never prefills existing note text

[Bead Pages](../README.md) / bob-cli-v0

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.84.final` · **Size:** small
**Created:** 2026-12-06 13:31:30 EST · **Closed:** 2026-12-06 21:14:32 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-tl][1] | Nearby gap-section paint defect (pin reveal ignores caret moves); fixes touch the same bob-ledger-tools gap-section files |
| related | [bead:bob-cli-tp][2] | Adjacent defect in the same Gap Note card surface family: the Mac card decode bug that silently dropped offers; both motivated the all-gaps-in-section inventory research |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tl/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tp/README.md

<!-- sase:links:end -->

## Description

Verified on bob-plugins origin/master in `plugins/bob-ledger-tools/src/249y-plugin-gap-note-card-modal.js` while consolidating the `^all-gaps-in-section` research (lead confirmation of the gem researcher's finding):

1. **Invalid fill action on past days.** `gapNoteFill()` falls back to `gapNoteFillText(this.pin)` whenever the modal is opened without an offer (i.e. by `{date, pin}` — Day Strip past-day click, Stats Dash Add/Edit), and `onOpen()` renders the `record it x=~HHMM ⧉` button with no date gate. `x=~HHMM` fills are today-only and `bob capture` refuses them on past days, so the card offers a copyable action that cannot work.
2. **No prefill when editing an existing note.** The input is created empty (`249y` `onOpen()` sets no value); editing an authored Gap Note silently discards the current text instead of prefilling it for revision.
3. (Context, same open path) The kicker degrades to a bare `GAP · HH:MM` with no end time, duration, or neighbour mini-ribbon because those come only from the offer bead.

These are live defects today, independent of the `^all-gaps-in-section` storage decision; the consolidated research (§2.2, §5.3) says they need fixing under either architecture. If `^all-gaps-in-section` is implemented, its card-upgrade work subsumes this bead.

---

\## Bug

- **Location:** `plugins/bob-ledger-tools/src/249y-plugin-gap-note-card-modal.js (gapNoteFill, onOpen)`

In Obsidian, open a past daily note's Day Strip and click a noted gap (or Stats Dash Add/Edit on a past day): the card opens via {date,pin} with an empty input despite existing note text and shows 'record it x=~HHMM ⧉', which bob capture refuses for past days.

Past-day gap annotation: editing overwrites instead of revising, and the fill chip teaches an action that always fails off-today.

## Notes

[2026-12-07T02:14:32Z · bob-cli-v3.land--1] Fixed by epic bob-cli-v3: 62be6526 hides the x=~HHMM fill chip on past days for every open path, and gapNotesOpen now resolves the kicker, mini-ribbon, and exact-pin note prefill from bob gaps list for every {date, pin} open (Day Strip, Stats Dash Add/Edit, ghost rows, row claim, picker). Proved by scripts/test-ledger-tools-gap-note-card.cjs: gap note pin match joins geometry and exact-pin text; gapNotes.open resolves a bare pin into kicker, ribbon, and prefill; gapNotes.open keeps the bare pin kicker when the list fetch fails; gapNotes.open skips the list fetch when context is already supplied; gap note modal hides the fill chip on past days. Deployed bob-ledger-tools 1.187.17 at 4ae06d91 (card-context) plus current master 5b22721e.

## References

- file:explicit:0186c5d121783c816fdb1980

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-v0: GapNoteModal opened by {date,pin} shows today-only x=~HHMM fill on past days and never prefills existing note text [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-v3.land--1][1] | Need v0 status before closing after card-context deploy | 2 |
| read-by | [agent:research.84.final][2] | Check status after timeout | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-v3.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.84.final/README.md

<!-- sase:referenced-by:end -->
