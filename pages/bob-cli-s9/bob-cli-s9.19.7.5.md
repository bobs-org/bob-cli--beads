# Bead: bob-cli-s9.19.7.5 — Recalibrate the editor CPU gate and bring the Gaps-section painter under it

[Bead Pages](../README.md) / [bob-cli-s9.19.7](bob-cli-s9.19.7.md) / bob-cli-s9.19.7.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1k4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1k4.md) · **Assignee:** `bob-cli-s9.19.7.5` · **Size:** medium
**Created:** 2026-12-05 06:25:32 EST · **Closed:** 2026-12-07 10:39:34 EST
**Plan:** [202612/s9\_closeout.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/s9_closeout.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-uy][1] | Upcoming Gaps performance work shares this renderer; acceptance remainder must first make ghost decorations legal |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-uy/README.md

<!-- sase:links:end -->

## Description

editor-gate: in bob-plugins, carry out bob-cli-s9.19.5: recalibrate the expanded editor CPU ceilings over athena and apollo runs, measure and memoize the Gaps-section painter, fail the gate on unmeasured registered editor extensions, deploy, and close bob-cli-s9.19.5.

## Notes

[2026-12-07T14:35:52Z · bob-cli-s9.19.7.5] PROPOSED FOLLOW-UP: pre-existing property-editor write-safety failure — scripts/test-ledger-tools-property-editor-write-safety.cjs "rename and delete close the open modal and clear dead Done buttons" (1 !== 0) fails identically on a clean archive of bob-plugins base 0fd09b57 (2/2 runs); already tracked by task bead bob-cli-vh

[2026-12-07T15:39:00Z · bob-cli-s9.19.7.5] PROPOSED FOLLOW-UP: path-gate the card-host, catalog, and note-ready-heading editor providers before they read the document. The new coverage guard brought them into the expanded gate. On a daily-note keystroke or scroll, several still scan the full text even though they paint nothing on a daily note; a per-provider probe put createNotebookCatalogExtension at about 1.1 ms/op. Return early by note species/path (as setupTrackCardUx already does) to cut expanded typing and cursor costs, then recalibrate.

[2026-12-07T15:39:05Z · bob-cli-s9.19.7.5] PROPOSED FOLLOW-UP: consider host-normalized expanded editor CPU ceilings. Apollo is 1.5-1.7x slower per op than athena, so the single ceiling set (max over both hosts x1.25) leaves athena 1.9-2.3x headroom, and an athena-only regression of up to about 90% would pass. Options: a per-host ceiling table keyed by hostname, or scaling by a short calibration microbenchmark run in the gate. Also noted: the legacy 12.5 ms typing ceiling passes on apollo native Node 24.15.0 but failed 2 of 3 quiet runs under the copied Node 22.14.0 process-wide clock.

[2026-12-07T15:39:34Z · bob-cli-s9.19.7.5] Verified (bob-plugins on 2293a177 + phase diff, committed via this turn's final declaration):
(1) RECALIBRATED expanded ceilings, max accepted run-best x1.25 rounded up to 0.5 ms: typing 73, cursor+scroll 54, selection 3.5, viewport 55 ms; legacy 12.5/6.5 unchanged. Basis: 12 accepted unchanged-tree runs, all at one-minute load <5 at start and end: athena Node 22.14.0 x6; apollo x6 (copied Node 22.14.0 x3, native nvm Node 24.15.0 x3). The apollo copies were temporary rsyncs without .git/node_modules, set up with npm ci, hash-matched to athena, and deleted afterward. Three loaded apollo attempts were rejected. Every sample is recorded in docs/develop/editor-performance.md.
(2) GAPS PAINTER: added to EXPANDED_HOTSPOTS and the workload. The daily fixture has timed ledger rows and a ## Gaps section; the gate asserts noted, covered, and needs-note classes plus a block ghost. The parse, ribbon, model, and paint are memoized in new fragment 278ea, with output identical to a fresh build (new memo test: scripted and 400 random edits, painter and ghost parity). The quadratic CR scan in 065 is now linear. Per-op typing outside the section fell from 6.4 to about 0.5 ms median, inside from 6.3 to 1.2, and cursor and viewport from 2.8 to about 0.12. gapSectionPaintViews is a Set the gate asserts. Selection rebuilds are unchanged.
(3) COVERAGE GUARD: the gate fails on any production editor registration that is in neither hotspot list nor the commented exemption list; 68 registrations, 58 timed, 10 exempt with counts. A self-check injects an unknown factory.
(4) CHECKS: the gate passes 12/12 on athena and on apollo (Node 24 3/3, Node 22 1/1). npm test on athena: 11682 pass, 1 fail, the pre-existing property-editor write-safety test, identical on clean 2293a177 and 0fd09b57 and tracked by bob-cli-vh (follow-up noted). npm run validate, build:check, and docs:check pass; fragments are at most 791 lines; the docs pages are under 6600 words.
(5) DEPLOYED with bob plugins sync (no -F): the vault bob-ledger-tools main.js matches the build (sha256 16966f29eeb26ad5...).
(6) bob-cli-s9.19.5 holds the ceilings and the Gaps per-op cost note. Its close was refused by the near-miss assigned-bead guard; the refusal is noted there and it is left for the land agent.
(7) Follow-ups recorded: bob-cli-vh pre-existing failure; path-gate card-host and catalog providers; host-normalized ceilings.

## Dependencies

- **Depends on:** [bob-cli-s9.19.7.4](bob-cli-s9.19.7.4.md) ✓ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.7.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.5/README.md) | [bob-cli-s9.19.7.5](bob-cli-s9.19.7.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@cb36bb3`](https://github.com/bobs-org/bob-plugins/commit/cb36bb3439ed7f1bac5aceb33cc522279b12689c) | perf(ledger-tools): memoize the Gaps-section painter and recalibrate the editor CPU gate | [bob-cli-s9.19.7.5](bob-cli-s9.19.7.5.md) | 2026-12-07 10:40:28 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.7.5][1] | Check for prior notes/work on this phase | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.5/README.md

<!-- sase:referenced-by:end -->
