# Bead: bob-cli-133.1.6 — Connect Capture panel typing, key routing and menu to CaptureCore

[Bead Pages](../README.md) / [bob-cli-133.1](bob-cli-133.1.md) / bob-cli-133.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-133--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-133.md) · **Assignee:** `bob-cli-133.1.6` · **Size:** medium
**Created:** 2026-12-22 12:06:54 EST · **Closed:** 2026-12-23 08:42:57 EST
**Plan:** [202612/recipe\_completion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recipe_completion.md)

## Description

mac-completion: In bob-mac-capture, track recipe keystrokes, sync and accept against current snapshots, implement startup and the pinned menu, verify real panel routing in hosted tests and measure the menu on Mac.

## Notes

[2026-12-23T09:48:52Z · bob-cli-133.1.6] MEASURED on the Mac: release builds, sase 0.46.13, synthetic drafts, real panel off screen, key press to the matching rows drawn. Base (300d4f81, with its own-repaint dismissal bypassed, since it otherwise shows no menu) and this change ran interleaved, 3 rounds of 30 samples. Per-round p95 in ms, base -> after: refresh %m 131-203 -> 30-37; #p 109-214 -> 33-49; #pl 122-225 -> 32-40; %effort: no rows -> 25-33; %effort:h no rows -> 26-38. p50 76-94 -> 19-30. These warm keystrokes meet the 50 ms budget. FIRST OPEN (% in an empty recipe, preview pane mounts on the same key), recorded separately: base p50 70-78, p95 121-194; after p50 45-54, p95 73-113 per round; 200 pooled samples p50 51, p95 95 and 101 per 100. That meets the 100 ms first-open budget only at its edge and does not meet 50 ms. The tail is sase lsp answering 60 ms or more late in about 6 of 100 opens; the rest stay under about 67 ms. Fresh rows behind held ones: p50 39-58, p95 51-158. capture-sase-lsp-bench, 60 cycles, base -> after: completion p95 1.88 -> 1.92 ms, sync and tokens p95 2.65 -> 2.72 ms, cold start 1184 -> 1112 ms. No regression over 20%.

[2026-12-23T09:49:04Z · bob-cli-133.1.6] PROPOSED FOLLOW-UP: sase lsp sometimes answers one completion 60 ms or more late (sase repo) — in the Capture panel this hit about 6 of 100 first menu opens, and it alone keeps first-open p95 near 100 ms instead of near 60 ms. It also happens with no panel: one edit and completion every 300 ms for 45 s gave p50 6.7 ms and p95 8.3 ms, with a single 71 ms reply at 30 s. A periodic catalog refresh in line with the request is a guess, not confirmed.

[2026-12-23T11:26:35Z · bob-cli-133.1.6--1] Rebased onto 073770f9 after the first green macOS gate, because 1171adc6 (Control-F Go To) changed nine of the same files. The merge was clean, but reading it found one gap: a key SwiftUI reported while the Go To card was open left the recipe store waiting for a text callback, so later clicks in that recipe were not analyzed. Fixed, with two new hosted tests in SaseCompletionHostedTests (testGoToClosesTheMenuAndEscapeGivesTheRecipeBack, testAKeySwiftUIReportsUnderTheCardStillCounts). On the combined tree: 3,928 portable tests, 3,302 of 3,303 hosted tests, test type-check, docs-check and all script suites pass. The one failure is the Refs flake noted separately. Latency was measured before the rebase. The gate must run again because files changed.

[2026-12-23T11:26:44Z · bob-cli-133.1.6--1] PROPOSED FOLLOW-UP: Refs scroll test is flaky — RefsInspectorScrollTests.testHostedShowKeepsPreviewOffsetAndMovesFilterCaretToEnd failed once in a full hosted run and 1 of 24 repeats alone on an unchanged tree ("inspector offset did not settle around 1050.04", offset 1051.5 to 1052.5). This phase changes no Refs file.

[2026-12-23T12:41:25Z · bob-cli-133.1.6--2] The second macOS gate passed (run 51320878506) on 073770f9. Then 20db131b (sync conflicts) and 8e0b92f7 (%c* clip expansion) landed in ten of the same files. The rebase was clean and reading the combination found nothing to change: clip keys are ignored inside a recipe, the clip's own edit cannot open the recipe menu, and Shift-Command-C ends the menu like the other leaving keys. On the combined tree 3,961 portable tests ran with no failure (2 skipped); of 3,335 hosted tests 3,243 passed, 91 render tests were skipped and 1 failed; the test type-check and all script suites pass. The hosted failure and the docs-check failure both exist on plain master and are noted separately. Latency was not measured again. CORRECTION to note 3: that hosted run was 3,211 passed, 90 skipped and 1 failed of 3,302, not 3,302 of 3,303 passed.

[2026-12-23T12:41:38Z · bob-cli-133.1.6--2] PROPOSED FOLLOW-UP: a Return held during a type expansion can still submit when Bob is slow — CaptureHomeRouteScopeHostedTests.testHeldReturnInFlightNeverSubmitsTheScopeToken failed once in a full hosted run, then passed 48 of 48 alone and 180 of 180 under load. resumeHeldTypeExpansionReturn waits for the expanded draft's analysis, and once 350 ms have passed since the expansion it submits instead of acting as Tab. Delaying that parse by 0.5 s makes the test fail 3 of 3 on plain master 8e0b92f7 and 3 of 3 with this phase, at the same line, so this phase did not cause it. A user would see a half-chosen route captured.

[2026-12-23T12:41:48Z · bob-cli-133.1.6--2] RESOLVED, no follow-up needed: bob-mac-capture docs-check failed on master because docs/protocol.md was over the 6,000-word reference budget by 2 words after 20db131b and 8e0b92f7. 816e2bfd trimmed it, and docs-check passes in a clean clone of 816e2bfd, which includes this phase's commit f874cef9.

[2026-12-23T13:42:57Z · bob-cli-133.1.6--4] VERIFIED on landed macOS CI. This phase is f874cef9 on bob-mac-capture master. Its own macOS job (run 51335143588) was cancelled before any step ran, so it tested nothing. The next commit, 816e2bfd, is f874cef9 plus edits to four docs pages and no code; Scripts/macos-ci-check --landed 816e2bfd passed on run 51338484205: build, both test shards, shard comparison, Swift format lint, bundle, signature, launch smoke test, install and reinstall, and the scripts job. Latency numbers are in note 1 and were measured before the two rebases, not repeated. First menu open meets its 100 ms budget only at the edge (p95 about 100 ms) because of late sase lsp replies, see note 2. Open follow-ups: notes 2, 4 and 6; note 7 is resolved.

## Dependencies

- **Depends on:** [bob-cli-133.1.5](bob-cli-133.1.5.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-133.1.7](bob-cli-133.1.7.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-133.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-133.1.6.md) | [bob-cli-133.1.6](bob-cli-133.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@f874cef`](https://github.com/bobs-org/bob-mac-capture/commit/f874cef94e0e0cdd261e32df2f1c2eff0e848a0a) | feat(capture): open the SASE recipe menu while you type and keep it steady | [bob-cli-133.1.6](bob-cli-133.1.6.md) | 2026-12-23 07:43:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-133.1.6--2][1] | Find the ordinal of the note to correct | 2 |
| read-by | [agent:bob-cli-133.1.7][2] | Check sibling phase notes and landed work | 1 |
| read-by | [agent:bob-cli-13b.land][3] | Check ownership of the 1,700-row completion performance test | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-133.1.6.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.7/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13b.land/README.md

<!-- sase:referenced-by:end -->
