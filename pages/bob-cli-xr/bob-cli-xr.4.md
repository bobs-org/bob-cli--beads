# Bead: bob-cli-xr.4 — Redesign the capture-panel title

[Bead Pages](../README.md) / [bob-cli-xr](README.md) / bob-cli-xr.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.97.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.97.plan.md) · **Assignee:** `bob-cli-xr.4` · **Size:** medium
**Created:** 2026-12-13 15:54:42 EST · **Closed:** 2026-12-13 22:54:19 EST
**Plan:** [202612/version\_identity.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/version_identity.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:b6f38804cf29cbdfedb1a12c | attached via sase artifact create --bead |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

mac-title: drop the BOB wordmark and show the glyph with both versions, per-side accents, honest states, and reviewed renders.

## Notes

[2026-12-14T01:20:19Z · bob-cli-xr.4] PROPOSED FOLLOW-UP: Name the intermittent bob-mac-capture portable-check failure — one `just portable-check` on athena reported 1 failure in 3392 CaptureCore/RefsCore tests; 7 later full test runs (6 after a small BobMacCaptureTests-only edit that portable-check does not build) passed. The failing test name was lost with the log, so capture `error: -` lines when it recurs.

[2026-12-14T01:20:25Z · bob-cli-xr.4] PROGRESS: an earlier session landed the title on bob-mac-capture master (ba705327, 7ff32d6f, 407f6af2, 11002d82; run 49182137283 green) and was killed before the render review. Review done on true Retina renders of the real view (saved as artifacts). Follow-up edits pending commit: pending state after bob is found again, removal of count compaction that could never clear the traffic lights (worst row is 385.5 pt, left edge 118 pt at 620), AppVersion tests, both-dirty futureLong layout case.

[2026-12-14T01:23:22Z · bob-cli-xr.4] PROPOSED FOLLOW-UP: The sase_artifact skill documents `sase artifact create -n <label>`, but the CLI only accepts `-l/--label`; `sase artifact create -b` (attach to bead) also hung past 2 minutes on apollo while the plain form returned at once.

[2026-12-14T01:23:29Z · bob-cli-xr.4] Final reviewed renders (real CapturePanelTitleView, Retina backing, off screen): file:explicit:b6f38804cf29cbdfedb1a12c (760 light), file:explicit:1f1e3dd19e81fa78fc8680b3 (760 dark), file:explicit:f31ba77d81f34cf393629e1e (620 light), file:explicit:756d6e9203b29984652232cd (620 dark).

[2026-12-14T02:42:20Z · bob-cli-xr.4--2] PROGRESS: the follow-up edits landed as bob-mac-capture 7e832b39, but its exact-SHA CI run 49196170444 went red on one test, BobVersionStoreTests.testFailureShowsUnknownAndRetriesOnNextShow (4 assertions, 6412 tests run). Cause is a race in the test, present since ba705327: it waited for the launch to be recorded plus a settings label that reads Unknown from init, so on a slow runner it asserted while the title was still correctly pending. No app code is wrong. Fix (uncommitted, test only): wait for presentation.cli.state == .unknown, then assert one launch. Bundle and typecheck-tests pass on a mac scratch copy; the macos-ci-check gate is next.

[2026-12-14T03:54:19Z · bob-cli-xr.4--4] VERIFIED: the capture-panel title redesign is on bob-mac-capture master at e74193d197669eb300d6a880758f3e645cc20faf. Its exact-SHA push CI run 49204295051 is green, and the pre-landing gate (Scripts/macos-ci-check, run 49200301127) passed lint, build, test, bundle, signature, launch smoke test, install and reinstall on the identical tree. Render review: the four final Retina renders in note 4 (760 and 620, light and dark); the app code is unchanged since that review's gate run 49191476104. Follow-up fixes landed after the first green run 49182137283: in 7e832b39, the title shows pending when bob is found again, count compaction that could never clear the traffic lights is removed, and AppVersion tests are added; in e74193d1 (test only), BobVersionStoreTests.testFailureShowsUnknownAndRetriesOnNextShow waits for the title half itself, fixing the race that failed CI run 49196170444 on 7e832b39. No epic symbols remain. Notes 1 and 3 hold PROPOSED FOLLOW-UPs for the land agent.

## Dependencies

- **Depends on:** [bob-cli-xr.3](bob-cli-xr.3.md) ✓ · ⧖ 2026-12-13
- **Blocks:** [bob-cli-xr.5](bob-cli-xr.5.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-xr.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-xr.4.md) | [bob-cli-xr.4](bob-cli-xr.4.md) | 6 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@ba70532`](https://github.com/bobs-org/bob-mac-capture/commit/ba705327185c6ef2f3851cc1a754ac01826ed3a0) | feat(capture): show both build versions in the panel title | [bob-cli-xr.4](bob-cli-xr.4.md) | 2026-12-13 17:33:41 EST |
| bob-mac-capture | [`bob-mac-capture@7ff32d6`](https://github.com/bobs-org/bob-mac-capture/commit/7ff32d6feaf743a3560498bab2a64ac0ef11023a) | fix(capture): qualify the title-half factories in the version store | [bob-cli-xr.4](bob-cli-xr.4.md) | 2026-12-13 17:42:12 EST |
| bob-mac-capture | [`bob-mac-capture@407f6af`](https://github.com/bobs-org/bob-mac-capture/commit/407f6af27f4a48afda5b0dc142270b2464a12bdb) | fix(capture): wait for the CLI read in the app-highlight test | [bob-cli-xr.4](bob-cli-xr.4.md) | 2026-12-13 18:14:17 EST |
| bob-mac-capture | [`bob-mac-capture@11002d8`](https://github.com/bobs-org/bob-mac-capture/commit/11002d8273cedf5cdf3ab61b1115b9cc03fd9665) | fix(capture): hide the title anchor in design renders | [bob-cli-xr.4](bob-cli-xr.4.md) | 2026-12-13 19:00:20 EST |
| bob-mac-capture | [`bob-mac-capture@7e832b3`](https://github.com/bobs-org/bob-mac-capture/commit/7e832b39398d639266e8e4bbe89c05fe3139f439) | fix(capture): show a newly found bob as pending in the title | [bob-cli-xr.4](bob-cli-xr.4.md) | 2026-12-13 21:06:44 EST |
| bob-mac-capture | [`bob-mac-capture@e74193d`](https://github.com/bobs-org/bob-mac-capture/commit/e74193d197669eb300d6a880758f3e645cc20faf) | test(capture): wait for the failed version read before asserting | [bob-cli-xr.4](bob-cli-xr.4.md) | 2026-12-13 22:17:24 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xr.4][1] | check phase notes and remaining work | 2 |
| read-by | [agent:bob-cli-xr.4--1][1] | Continue the phase after the passing macOS gate | 1 |
| read-by | [agent:bob-cli-xr.5][2] | Check predecessor mac-title landed so settings can reuse store | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-xr.4.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-xr.5/README.md

<!-- sase:referenced-by:end -->
