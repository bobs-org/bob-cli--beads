# Bead: bob-cli-ts.1 — Snapshot engine: breakable boxes, escapes, clip tripwire, clean footer

[Bead Pages](../README.md) / [bob-cli-ts](README.md) / bob-cli-ts.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ji](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ji.md) · **Assignee:** `bob-cli-ts.1` · **Size:** medium
**Created:** 2026-12-03 10:56:53 EST · **Closed:** 2026-12-03 11:53:25 EST
**Plan:** [202612/album\_reading\_editions.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_reading_editions.md)

## Description

snapshot_fixes: make BobCallout and BobEmbed break across pages (framed), honor CommonMark backslash escapes, make a clipped page box a render error, print bob-bank fences as live queries, and remove PUA hyphens from footer text.

## Notes

[2026-12-03T16:53:20Z · bob-cli-ts.1--1] PROPOSED FOLLOW-UP: Fix the existing clippy::collapsible_if errors in src/native/capture/pomodoro_close.rs:368,385 and src/native/capture_language/clip_placement.rs:489. The same sites were recorded reproducing on clean base HEAD 2cd09bff by bob-cli-tr.1; both files are unchanged through this phase base HEAD 93ffd7ad, and the current just check reports the same three errors. Tracked by bob-cli-tf.

[2026-12-03T16:53:25Z · bob-cli-ts.1--1] Snapshot fixes implemented and focused render tests passed. Both live scratch renders completed with writes: none; inspected the 9-page area PDF for page breaks and footer clearance. git diff --check and epic-symbols are clean. just check still fails only on the pre-existing clippy::collapsible_if sites tracked by bob-cli-tf and recorded as a proposed follow-up.

## Dependencies

- **Blocks:** [bob-cli-ts.3](bob-cli-ts.3.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-ts.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.1.md) | [bob-cli-ts.1](bob-cli-ts.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f8f88e6`](https://github.com/bobs-org/bob-cli/commit/f8f88e6e1c135fcabb64bf65cede20e1246b5a66) | fix(note-snapshot): harden print rendering | [bob-cli-ts.1](bob-cli-ts.1.md) | 2026-12-03 11:54:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ts.1--1][1] | Verify the assigned phase closed with the required verification note | 3 |
| read-by | [agent:bob-cli-ts.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.land.md

<!-- sase:referenced-by:end -->
