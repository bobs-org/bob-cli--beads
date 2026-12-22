# Bead: bob-cli-11y.6 — Unified copy, Closed capsule, and the session snapshot cache

[Bead Pages](../README.md) / [bob-cli-11y](README.md) / bob-cli-11y.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9y.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9y.plan.md) · **Assignee:** `bob-cli-11y.6` · **Size:** medium
**Created:** 2026-12-21 10:35:46 EST · **Closed:** 2026-12-21 14:49:58 EST
**Plan:** [202612/task\_picker\_closed\_scope.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_picker_closed_scope.md)

## Description

mac-scope-presentation: Closed / Open copy and Done / Cancelled badges, the amber archivebox capsule button, a session snapshot cache for 0 ms return toggles, failure states, and VoiceOver announcements.

## Notes

[2026-12-21T18:06:31Z · bob-cli-11y.6] PROPOSED FOLLOW-UP: Run Scripts/capture-perf-report on a live Mac session of the new cache — return toggle ≤16 ms local-filter; first Closed fetch ≤100 ms picker-open p95. Cache contract is unit-tested (return toggle 0 subprocess); this phase had no live signpost session.

[2026-12-21T19:49:58Z · bob-cli-11y.6--2] Closed/Open picker chrome, amber archivebox capsule, and session snapshot cache landed in bob-mac-capture. Command-X and the capsule toggle Closed ⇄ Open on /, ((, ~, and ~~. Return toggles restore the cached snapshot with no subprocess; the first Closed fetch is latest-wins while rows stay visible. VoiceOver announces Showing closed/open tasks. Verified: just docs-check passed; athena just portable-check 3653 tests 0 failures; Mac scratch just bundle && just typecheck-tests passed; Scripts/macos-ci-check green on snapshot SHA 3ce168730f3c23285c3acff2326f9fc38a89ba95 (run 50878082386) with Lint Swift formatting, Build, Test, Bundle, Verify plist and signature, Launch smoke test, and Install and reinstall all ok.

[2026-12-21T20:16:47Z · bob-cli-11y.6--3] PROPOSED FOLLOW-UP: Queued macos-26 GitHub Actions jobs on bobs-org/bob-mac-capture are cancelled after ~15 minutes with no runner, 0 billable time, and no logs. Post-push exact-SHA run 50885618106 for a830ce43 was cancelled this way while leftover macos-ci-check snapshot 50884362793 occupied the runner. Teach Scripts/macos-ci-check and post-push exact-SHA watches to wait until no macos-26 job is in_progress before pushing or watching a new run.

## Dependencies

- **Depends on:** [bob-cli-11y.5](bob-cli-11y.5.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-11y.7](bob-cli-11y.7.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-11y.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11y.6.md) | [bob-cli-11y.6](bob-cli-11y.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@a830ce4`](https://github.com/bobs-org/bob-mac-capture/commit/a830ce43a1b5d5e62e4b67fc8cfb5534c72cf4d8) | feat(capture): present Closed/Open picker chrome with a session snapshot cache | [bob-cli-11y.6](bob-cli-11y.6.md) | 2026-12-21 14:54:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11y.6--2][1] | Confirm bob-cli-11y.6 closed and parent epic still open | 2 |
| read-by | [agent:bob-cli-11y.8][2] | Sibling phase outcomes for the docs sweep | 1 |
| read-by | [agent:bob-cli-11y.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11y.6.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.8/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11y.land.md

<!-- sase:referenced-by:end -->
