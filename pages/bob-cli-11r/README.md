# Bead: bob-cli-11r — Static gcal note catalog prints an event-scope clear hint for an orphaned series note on an ineligible master

[Bead Pages](../README.md) / bob-cli-11r

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-11c.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11c.land/README.md) · **Size:** small
**Created:** 2026-12-20 17:02:50 EST

## Description

\## Bug

- **Location:** `src/native/gcal/note.rs lookup_orphans (out_of_scope branch) and print_list_human orphan clear hint`

Proposed by bob-cli-11c.8 (PROPOSED FOLLOW-UP note #1); triaged by the bob-cli-11c land agent, who confirmed by code reading that the defect predates the epic (the same `out_of_scope` construction exists at `12d879743^`).

Steps: in a vault whose journal holds a live **series-scope** private note (`bob gcal note -s series -i <master> -- text`) for a recurring event whose master is not eligible (for example transparent / free), run `bob gcal note` (human catalog). `lookup_orphans` in `src/native/gcal/note.rs` reaches the `!is_eligible(&event)` branch and builds `Orphan { event_id: Some(event.key.event_id), series: event.series_id, .. }`. For a master, `series_id` is `None`, so `event_id` holds the master id even though the stored key is a series key. `print_list_human` then prints the clear hint `bob gcal note -c -i <master>` (event scope), which exits 2 instead of clearing the series note. The fix: build the hint from the stored key and scope (`record.key` + `record.scope`), emitting `bob gcal note -c -s series -i <key>` for series-scope orphans. Keep `bob gcal note -l -a -f json` byte-identical (Mac contract, `decisions:mac-capture-is-a-thin-client`); the browse walk's clear-only orphan card already clears the exact stored key correctly.


Anyone following the catalog's printed clear hint for an orphaned all-events note on an ineligible series gets exit 2 and the stale note stays; they must know to add `-s series` themselves or use the `bob gcal note -e` browse walk's orphan card.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11r: Static gcal note catalog prints an event-scope clear hint for an orphaned series note on an ineligible master [open]"]
```
