# Bead: bob-cli-pc — Podcast -f overwrite reports name what the new dossier attached (duration, capture, pages)

[Bead Pages](../README.md) / bob-cli-pc

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-os.land` · **Size:** small
**Created:** 2026-11-22 04:06:52 EST

## Description

\## Feature proposal

Proposed by bob-cli-os.10 note #1 (PROPOSED FOLLOW-UP); triaged by the bob-cli-os land agent.

`bob ref create <Spotify episode> -f overwrite` (real and `-d`) prints only the generic overwrite block (overwrite/title/archive/task/audio/sync). The dossier report lines a fresh create prints are missing: `duration:`, `capture: episode dossier · N chapters · publisher show notes · publisher transcript N words`, and `pages: N · size: …`. Both legacy-ref upgrades did attach publisher transcripts (59 and 37 pages), but the report never said so.

Root cause: `overwrite_podcast` (`src/native/highlights_ref/create/podcast_route.rs`) hands off to the shared `finish_local_overwrite` → `overwrite::local::print_success`, which every overwrite route shares. Its dry run calls `overwrite::local::print_dry_run` before any metadata fetch. Proposal:
- after a real podcast overwrite, print `duration:`, `capture:` (`Dossier::capture_summary`), and `pages:`/`size:` before the final `sync:` line (that likely means splitting `print_success_report` from `print_commit_result` the way `collection.rs` does);
- optionally, have the `-d` overwrite fetch metadata and print the `feed:`/`transcript:` dry-run lines, as a fresh `-d` does.

Extend `tests/cli/highlights/podcast_create.rs::reread_files_a_second_reading_and_overwrite_replaces_in_place`.


The epic plan only required overwrite to keep parity with the arXiv route, and arXiv, web, and podcast overwrites all print the same generic block today. A podcast-specific report is a new capability beyond the landed epic, not an epic defect.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-pc: Podcast -f overwrite reports name what the new dossier attached (duration, capture, pages) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-os.land][1] | Confirm link and status writes after a timed-out batch | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-os.land/README.md

<!-- sase:referenced-by:end -->
