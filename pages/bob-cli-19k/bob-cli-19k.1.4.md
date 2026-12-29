# Bead: bob-cli-19k.1.4 — Red dots, the status hint, and the setting

[Bead Pages](../README.md) / [bob-cli-19k.1](bob-cli-19k.1.md) / bob-cli-19k.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-19k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-19k.plan.md) · **Assignee:** `bob-cli-19k.1.4` · **Size:** medium
**Created:** 2026-12-28 11:37:01 EST · **Closed:** 2026-12-28 17:17:30 EST
**Plan:** [202612/capture\_panel\_spellcheck.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_spellcheck.md)

## Description

marks: in bob-mac-capture, check bob's words with the macOS spell checker, apply the vault-word guard, and paint dots plus one status hint behind one setting.

## Notes

[2026-12-28T20:51:24Z · bob-cli-19k.1.4] Implemented in bob-mac-capture (uncommitted until macOS CI is green): SpellingChecker protocol, CaptureSpellingStore, CaptureSpelling core types, red dots, status hint, Settings > Spelling, signposts, fake-bob capture-lexicon, Scripts/generate-spelling-fixtures.sh, docs/spelling.md (own page because capture-panel.md and protocol.md sit at the 6000-word budget). Guard measured on the Mac over the real 6,634-word list: macOS does not know 613; the guard holds back 89 (88 without a swap), under the 150 limit, so a swap stays one edit. A check takes 0.16 ms p50, 0.19 ms p95; a suggestion 14 ms p50, 24 ms p95. Verified so far: just portable-check, docs-check, check-scripts, Mac scratch bundle and typecheck-tests. Hosted Mac tests run only in CI.

[2026-12-28T20:51:31Z · bob-cli-19k.1.4] PROPOSED FOLLOW-UP: Spelling guard marks joined words — 49 of the 89 vault words the guard holds back only because macOS suggests splitting them in two, which the plan counts as one edit (an added space). Most are ordinary compound or product names, so not counting an added space would about halve the wrong marks. Kept as planned; decide after some use.

[2026-12-28T22:17:30Z · bob-cli-19k.1.4--2] Landed in bob-mac-capture as 68a854b6403b on origin/master (tree e9e37cf03e6b). Pre-landing macOS CI run 52383433490 passed on the identical tree: 6,637 tests, 0 failures, including CaptureSpellingTests, CaptureSpellingStoreTests and CaptureSpellingHostedTests; bundle, launch and install steps passed. Scripts/macos-ci-check --landed exited 0 by matching those same files. The commit's own master run 52395687182 was still in progress at close (scripts job green, macos job running); it also covers the landed bundle stamp, which the match does not. No epic symbols.

## Dependencies

- **Depends on:** [bob-cli-19k.1.1](bob-cli-19k.1.1.md) ✓ · ⧖ 2026-12-28
- **Depends on:** [bob-cli-19k.1.2](bob-cli-19k.1.2.md) ✓ · ⧖ 2026-12-28
- **Depends on:** [bob-cli-19k.1.3](bob-cli-19k.1.3.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [bob-cli-19k.1.5](bob-cli-19k.1.5.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-19k.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-19k.1.4.md) | [bob-cli-19k.1.4](bob-cli-19k.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@68a854b`](https://github.com/bobs-org/bob-mac-capture/commit/68a854b6403b01339119ea90de22073f18c72b89) | feat(capture): mark likely typos in the draft with red dots | [bob-cli-19k.1.4](bob-cli-19k.1.4.md) | 2026-12-28 17:06:51 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19k.1.4--1][1] | Confirm scope and notes before landing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-19k.1.4.md

<!-- sase:referenced-by:end -->
