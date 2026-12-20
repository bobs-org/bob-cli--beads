# Bead: bob-cli-11s — gcal is\_not\_found\_error treats malformed gog replies (bad\_json) as confirmed event absence

[Bead Pages](../README.md) / bob-cli-11s

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-11c.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11c.land/README.md) · **Size:** medium
**Created:** 2026-12-20 17:03:04 EST

## Description

\## Bug

- **Location:** `src/native/gcal/note.rs is_not_found_error and its callers (lookup_orphans List mode, lookup_exact, by-key clear)`

Proposed by bob-cli-11c.8 (PROPOSED FOLLOW-UP note #2); triaged by the bob-cli-11c land agent, who confirmed the predicate is unchanged from before the epic (`is_not_found_error` at `12d879743^:src/native/gcal/note.rs`).

`is_not_found_error` (`src/native/gcal/note.rs`) returns true for `error.kind() == "bad_json"`, so a malformed or empty gog reply (for example a successful calendar event reply of `{}`) is treated as confirmed absence. Effects: `lookup_orphans` in `OrphanLookup::List` mode lists a live note as `not_found` in the static catalog (the browse walk already excludes `bad_json`), `lookup_exact` skips a calendar that actually holds the event, and one-shot by-key clear paths can accept a clear for a note whose event is still live. Repro with the fake gog in `tests/gcal_support`: make `event` return `{}` for a noted event id, then run `bob gcal note` and observe the noted event under the orphan section. Fix: separate "malformed reply" from "not found" in the shared predicate (callers that need the old leniency opt in explicitly), and check `-f json` orphan output compatibility (`decisions:mac-capture-is-a-thin-client`) before changing what the static list emits.


A transient malformed gog reply can make Bryan's static catalog call a live private note an orphan and print a clear hint for it, and can let one-shot by-key clears remove a note whose event still exists. Low frequency, but it silently loses note truth.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11s: gcal is_not_found_error treats malformed gog replies (bad_json) as confirmed event absence [open]"]
```
