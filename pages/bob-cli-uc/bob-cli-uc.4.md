# Bead: bob-cli-uc.4 — Cabinets, rail, and body styling (bob-plugins)

[Bead Pages](../README.md) / [bob-cli-uc](README.md) / bob-cli-uc.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ju](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ju.md) · **Assignee:** `bob-cli-uc.4` · **Size:** medium
**Created:** 2026-12-04 06:15:18 EST · **Closed:** 2026-12-04 14:54:48 EST
**Plan:** [202612/track\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_card.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:83422d7b77ee554da65b57d2 | attached via sase artifact create --bead |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

card-floor: make the Records cabinet closed by default with occurrence-exact row mapping, fix the cursor-relative open-record command, add the Tracks cabinet to the Track Card, give the read-only Properties cabinet a truthful stamp and locked `+` editor, refine the rail, and fix the body CSS for record sections and featured quotes.

## Notes

[2026-12-04T14:43:17Z · bob-cli-uc.2.1.land] LANDER FOLLOW-UP: bob-cli-uc.2.1.2 #3 and bob-cli-uc.2.1.3 #2 both report the visible writer trailer below populated tracks in Live Preview. Routed as DISCOVERED ISSUE on bob-cli-uc for body-polish review; screenshots are attached to those proposing beads. Preserve stored bytes/digest and empty-track header ownership. This is not a blocker for the nested header-ownership closeout.

[2026-12-04T19:41:49Z · bob-cli-uc.4--7] PROPOSED FOLLOW-UP: Investigate the unrelated full-suite timing variance in task-link marks: the 1,000-line viewport build repeatedly exceeded its CPU threshold in npm test (most recently 28.9ms), while the same test file passed 37/37 in isolation. Evidence: file:explicit:83422d7b77ee554da65b57d2.

[2026-12-04T19:54:48Z · bob-cli-uc.4--7] Verified: npm test passes (11,285 unit, 5 skipped; 47 performance), the exact real Obsidian floor suite passes 37/37, and bob-ledger-tools main.js/styles.css synced after the landed-base refresh. Docs unchanged; no bob-cli-uc.4 symbol remains in the epic-symbol catalog or lowercase justfile. The unrelated timing variance is recorded as a proposed follow-up.

## Dependencies

- **Depends on:** [bob-cli-uc.3](bob-cli-uc.3.md) ✓ · ⧖ 2026-12-04
- **Blocks:** [bob-cli-uc.5](bob-cli-uc.5.md) ✓ · ⧖ 2026-12-04

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-uc.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.4.md) | [bob-cli-uc.4](bob-cli-uc.4.md) | 5 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@bd0b546`](https://github.com/bobs-org/bob-plugins/commit/bd0b546c3cb947c65f3c8a394c023e48d3cac0fc) | feat(track-card): polish cabinets and section styling | [bob-cli-uc.4](bob-cli-uc.4.md) | 2026-12-04 11:51:17 EST |
| bob-plugins | [`bob-plugins@5880025`](https://github.com/bobs-org/bob-plugins/commit/5880025446fc8051e3b55a479af489e2c2fb82d3) | fix(e2e): avoid duplicate nouns in track floor fixture | [bob-cli-uc.4](bob-cli-uc.4.md) | 2026-12-04 12:15:26 EST |
| bob-plugins | [`bob-plugins@2d01b20`](https://github.com/bobs-org/bob-plugins/commit/2d01b20340bd333aec806dfaccc77f56eaf72ac6) | fix(ledger): honor Track Card cabinet rule defaults | [bob-cli-uc.4](bob-cli-uc.4.md) | 2026-12-04 12:34:34 EST |
| bob-plugins | [`bob-plugins@e8fb1e6`](https://github.com/bobs-org/bob-plugins/commit/e8fb1e6215789bf27862ea108e5511315b83cfcf) | test(track-card): report floor runtime diagnostics | [bob-cli-uc.4](bob-cli-uc.4.md) | 2026-12-04 12:46:23 EST |
| bob-plugins | [`bob-plugins@ce4d752`](https://github.com/bobs-org/bob-plugins/commit/ce4d7528af7b4a974c47a743fe76f854baa14fca) | fix(track-card): resolve cabinet and reading regressions | [bob-cli-uc.4](bob-cli-uc.4.md) | 2026-12-04 14:56:36 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uc.4--3][1] | Inspect phase scope and recorded verification before closeout | 1 |
| read-by | [agent:bob-cli-uc.4--5][1] | Verify phase scope and closeout criteria | 1 |
| read-by | [agent:bob-cli-uc.4--6][1] | Determine whether the floor-suite cabinet failure falls within this phase's scope | 1 |
| read-by | [agent:bob-cli-uc.4--7][1] | Check the phase acceptance scope for the newly exposed real Obsidian Track Card body style assertion before repairing the floor suite. | 3 |
| read-by | [agent:bob-cli-uc.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.4.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.land.md

<!-- sase:referenced-by:end -->
