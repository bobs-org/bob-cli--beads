# Bead: bob-cli-133.1.5 — Make CaptureCore completion decisions and edits reliable

[Bead Pages](../README.md) / [bob-cli-133.1](bob-cli-133.1.md) / bob-cli-133.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-133--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-133.md) · **Assignee:** `bob-cli-133.1.5` · **Size:** medium
**Created:** 2026-12-22 12:06:53 EST · **Closed:** 2026-12-23 02:30:00 EST
**Plan:** [202612/recipe\_completion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recipe_completion.md)

## Description

mac-core: In bob-mac-capture, add the shared fixture and pure decisions, edit validation, ranking, row presentation data and request context. Extend the portable opt-in session tests and capture the Mac baseline.

## Notes

[2026-12-22T18:19:39Z · bob-cli-133.1.5] Mac panel measurements for mac-core, base 96bdece6 against this phase, release builds, sase 0.46.13, bob 0.10.0+164, synthetic drafts, off-screen scratch panel. (1) As the app is, typing shows NO SASE menu at all: 0 rows for %, %m, #, #p, #pl. (2) With the repaint dismissal bypassed (see follow-up), interleaved A/B, 3x30 samples each: no regression. Round 3, similar load, base/after p50: first open % 77/75 ms, refresh %m 78/78, #p 90/88, #pl 82/85. p95 was 115-580 ms on both sides because the Mac was busy (load 7-10, first run 27), so it is not a clean p95. The 50 ms budget is missed at the median on the base revision too. %effort: values show no rows on either side (defect 2, panel still uses the old filter). (3) capture-sase-lsp-bench base/after: warm completion p95 1.99/1.99 ms, cycle p95 2.82/2.78 ms. The server is about 2 ms of the 75 ms, so the time is in the app. athena base: completion p95 9.25 ms. sase-menu-bench.tgz has the harness and a README so mac-completion can repeat this.

🔒 sase-menu-bench.tgz
🔒 mac-baseline.txt
🔒 mac-ab.txt

[2026-12-22T18:19:54Z · bob-cli-133.1.5] PROPOSED FOLLOW-UP: mac-completion must stop the panel from closing its own SASE menu — CapturePanelModel.editorSelectionDidChange dismisses an open SASE session whenever isApplyingProgrammaticDraft is true. applyParse opens the session and then applyHighlighting repaints the attributed draft, whose selection echo runs that branch, so with the real SwiftUI editor the menu closes before the reply arrives. Measured on the Mac: 210 of 210 dismissals were programmatic, and the server had returned 56 rows for %, 110 for # and 10 for #p. Hosted tests miss it because they drive the model without the SwiftUI editor. This is probably why Capture completion looks absent. Fix it in mac-completion (bob-cli-133.1.6) with a hosted test that mounts the real editor.

[2026-12-22T18:20:03Z · bob-cli-133.1.5] PROPOSED FOLLOW-UP: the Mac SASE menu misses its 50 ms p95 budget before this epic changes the panel — about 75-90 ms p50 from keystroke to presented rows on 96bdece6 while sase lsp answers in 2 ms. mac-completion (bob-cli-133.1.6) needs to find the app-side time and re-measure on a quiet Mac. Also consider a 10 s completion timeout there, as the Obsidian phase has: the first %w: list took 4.3 s in planning and Capture gives up at 5 s. Newer typing now frees a slow request at once.

[2026-12-23T07:30:00Z · bob-cli-133.1.5--5] Landed in bob-mac-capture as 562830e30ab86ff9476606df7acf9954d34bae94 ("feat(sase): decide recipe completion and edits in CaptureCore"), confirmed on origin/master. bob-cli has no changes for this phase.

Landed macOS CI: run 51236207241, that commit's own run (not a reused one), is green on attempt 4. The macos job passed Build, Test 1/2, Test 2/2, Compare shards, Lint, Bundle, plist and signature, Launch smoke test, and Install and reinstall; the scripts job passed too. The previous landed check exited 2 because the macos job was cancelled before any step ran, not because a test failed. Newer master commits that contain this one are also green: 7ea8cb49 (run 51252762604) and f271eb54 (run 51258213528).

Before landing: macOS CI run 51156028769 was green on attempt 4 for tree 3db99bb0 on base e1c70167; attempts 1 to 3 failed only because no hosted Mac picked up a job. After a clean fast-forward to faa671f2: lint, swift build --build-tests, 3801 portable tests (2 opt-in skips, 0 failures) and docs-check passed. On the earlier 96bdece6 base: the opt-in test against installed sase 0.46.14, Mac bundle.sh and typecheck-tests passed, and an interleaved Mac A/B showed no regression.

Not solved by this phase: (1) the Mac SASE menu misses its 50 ms budget, and already did on the base revision (about 75-90 ms p50). (2) The panel still closes its own SASE menu on repaint; that fix belongs to mac-completion (bob-cli-133.1.6). Notes 1 to 3 hold the bench and both follow-ups. (3) The fixed-server assertions (CAPTURE_TEST_SASE_FIXED=1) still fail against sase 0.46.14, as expected until server-context ships.

## Attachments

- 🔒 mac-ab.txt · text/plain · 4.07129 KiB (private attachment)
- 🔒 mac-baseline.txt · text/plain · 1.44141 KiB (private attachment)
- 🔒 sase-menu-bench.tgz · application/gzip · 5.63086 KiB (private attachment)

## Dependencies

- **Blocks:** [bob-cli-133.1.6](bob-cli-133.1.6.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-133.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-133.1.5.md) | [bob-cli-133.1.5](bob-cli-133.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@562830e`](https://github.com/bobs-org/bob-mac-capture/commit/562830e30ab86ff9476606df7acf9954d34bae94) | feat(sase): decide recipe completion and edits in CaptureCore | [bob-cli-133.1.5](bob-cli-133.1.5.md) | 2026-12-22 22:17:31 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-133.1.5--3][1] | Confirm bead state before landing its commit | 2 |
| read-by | [agent:bob-cli-133.1.7][2] | Check sibling phase notes and landed work | 1 |
| read-by | [agent:bob-cli-13b.land][3] | Attribute precommit counts, stops and landed waits for the approved bob-cli-13b comparison | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-133.1.5.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.7/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13b.land/README.md

<!-- sase:referenced-by:end -->
