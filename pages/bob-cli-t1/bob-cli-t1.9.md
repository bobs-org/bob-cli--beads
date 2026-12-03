# Bead: bob-cli-t1.9 — Latest-wins lanes, zero-debounce alias handoff, one completion per gesture

[Bead Pages](../README.md) / [bob-cli-t1](README.md) / bob-cli-t1.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j0.md) · **Assignee:** `bob-cli-t1.9` · **Size:** medium
**Created:** 2026-12-02 09:13:16 EST · **Closed:** 2026-12-02 13:14:04 EST
**Plan:** [202612/capture\_panel\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)

## Description

mac-lanes: in bob-mac-capture, run lanes latest-wins (no SIGTERM merely because a newer draft exists) and split background completion work off the keystroke lane. Hand sigil-alias rewrites to analysis with zero debounce, fetch the token-start pool once instead of refetching at the ten sites, and queue a fast Return behind the current parse instead of dropping it.

## Notes

[2026-12-02T15:35:11Z · bob-cli-t1.9] PROPOSED FOLLOW-UP: docs-check lint fails on bob-cli master docs/reference/capture-syntax.md over the 6000-word reference/ budget (6056 words). Reproduced with this phase's mac-capture docs mounted; capture-syntax.md is not in bob-mac-capture and was not edited here.

[2026-12-02T16:59:38Z · bob-cli-t1.9--2] PROPOSED FOLLOW-UP: macos-ci-check discovery uses gh run list --commit (GitHub head_sha), which returned no runs for the full 300s window while unfiltered gh run list and gh run view already showed snapshot 422ea254 run 46928697686 on ci/precommit/59534d59e552351606c13d742b8fb7d4. REST ?head_sha= was also empty for that SHA and for origin 1210957e. Consider listing recent push runs and matching SHA/branch client-side. Keep Scripts/macos-ci-check byte-identical with bob-cli scripts/dev/macos-ci-check.

[2026-12-02T18:14:04Z · bob-cli-t1.9--4] mac-lanes: latest-wins lanes (no SIGTERM merely because a newer draft exists), completion-background for // prefetch and pull-in, leading-edge analysis, alias handoff debounce 0, one token-start capture-complete per picker gesture, queued Return. Empty Bob token-start query seeds the typed fragment. Linux portable-check 3007 tests green; Mac scratch typecheck PASS; macos-ci-check green (snapshot 2e2596de / run 46934145675; origin d08be92b / run 46934115872).

## Dependencies

- **Blocks:** [bob-cli-t1.10](bob-cli-t1.10.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.14](bob-cli-t1.14.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t1.2](bob-cli-t1.2.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.9.md) | [bob-cli-t1.9](bob-cli-t1.9.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@bb97702`](https://github.com/bobs-org/bob-mac-capture/commit/bb9770227529d69089c93871944d2aeefdc42500) | feat(capture): keep in-flight lanes and fetch one token-start pool | [bob-cli-t1.9](bob-cli-t1.9.md) | 2026-12-02 10:38:52 EST |
| bob-mac-capture | [`bob-mac-capture@1210957`](https://github.com/bobs-org/bob-mac-capture/commit/1210957ed313a212c13e5e5266a33e8428f09d26) | fix(capture): resume cancelled lane waiters and fetch token-start pools once | [bob-cli-t1.9](bob-cli-t1.9.md) | 2026-12-02 11:46:40 EST |
| bob-mac-capture | [`bob-mac-capture@d08be92`](https://github.com/bobs-org/bob-mac-capture/commit/d08be92bea619bc5bf5fd0d2e3ac259eb21ba652) | fix(capture): seed picker filter when Bob's token-start query is empty | [bob-cli-t1.9](bob-cli-t1.9.md) | 2026-12-02 12:39:14 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t1.9--1][1] | Need the phase scope, design file, and notes after macos-ci-check failed | 2 |
| read-by | [agent:bob-cli-t1.9--3][1] | mac-lanes phase status after hosted Test red | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.9.md

<!-- sase:referenced-by:end -->
