# Bead: bob-cli-113.5 — Bob Mac Capture preview fix and Bob Refs video support

[Bead Pages](../README.md) / [bob-cli-113](README.md) / bob-cli-113.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9t.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9t.plan.md) · **Assignee:** `bob-cli-113.5` · **Size:** medium
**Created:** 2026-12-19 06:52:26 EST · **Closed:** 2026-12-19 17:50:04 EST
**Plan:** [202612/youtube\_ref\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/youtube_ref_notes.md)

## Description

mac-refs-video-support: fix CaptureRefPresentation %l ordering, add RefKind.video, red tint, thumbnail, channel captions, search synonyms, Shift-Return watch, and Copy Moment in bob-mac-capture.

## Notes

[2026-12-19T21:37:46Z · bob-cli-113.5--esc_0cfcc62d] PROPOSED FOLLOW-UP: Corroborate existing flake bead bob-cli-v4 (+1) — bob-mac-capture master CI run 50538486093 (https://github.com/bobs-org/bob-mac-capture/actions/runs/50538486093) on 7157796c49fa76f8abb343b7651668f99211f2bf failed only CaptureCoreTests.BobProcessClientTests.testBackgroundCompletionLaneDoesNotKillKeystrokeCompletion at BobProcessClientTests.swift:26 with caught error "expired" (7.767s; 6742 tests, 1 skipped, 1 failure), while precommit Scripts/macos-ci-check run 50534529358 passed every step and 7157796c never touched BobProcessClient or fake-bob capture-complete.

[2026-12-19T21:37:53Z · bob-cli-113.5--esc_0cfcc62d] PROPOSED FOLLOW-UP: Regenerate docs/develop/decisions.md (just docs-gen) for bob-cli@0fd86da8 (from active epic bob-cli-114 / bob-cli-114.5) — bob-mac-capture just docs-check passed assemble/lint and direct bob-docs build/urls/links all passed with bob-mac-capture mounted, failing only in generated drift on unrelated docs/develop/decisions.md.

[2026-12-19T22:50:04Z · bob-cli-113.5--4] Verified phase mac-refs-video-support on bob-mac-capture master (7157796c + 44d257aae3c8770a9ae4bc04f735034e044b6443): portable-check 3587 passing; Mac scratch bundle.sh + typecheck-tests passing; check-scripts passing; bob-docs assemble/lint/build/urls/links passing with bob-mac-capture mounted (unrelated docs/develop/decisions.md drift noted in PROPOSED FOLLOW-UP #2); precommit Scripts/macos-ci-check run 50543494065 green; exact-SHA master CI run 50546498675 (https://github.com/bobs-org/bob-mac-capture/actions/runs/50546498675, macOS 26 SwiftPM job 155965749428) on 44d257aae3c8770a9ae4bc04f735034e044b6443 green across all steps (Check scripts, Lint Swift formatting, Build, Test, Bundle, Verify plist and signature, Launch smoke test, Install and reinstall); sase bead epic-symbols bob-cli-113.5 confirmed clean.

## Dependencies

- **Depends on:** [bob-cli-113.3](bob-cli-113.3.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [bob-cli-113.6](bob-cli-113.6.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-113.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-113.5.md) | [bob-cli-113.5](bob-cli-113.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@7157796`](https://github.com/bobs-org/bob-mac-capture/commit/7157796c49fa76f8abb343b7651668f99211f2bf) | feat(refs): video references with Shift-Return watch and Copy Moment | [bob-cli-113.5](bob-cli-113.5.md) | 2026-12-19 15:53:51 EST |
| bob-mac-capture | [`bob-mac-capture@44d257a`](https://github.com/bobs-org/bob-mac-capture/commit/44d257aae3c8770a9ae4bc04f735034e044b6443) | fix(refs): support Cmd-V paste in Copy Moment and add video UI tests | [bob-cli-113.5](bob-cli-113.5.md) | 2026-12-19 17:14:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-113.3][1] | Check phase 5 dependency on phase 3 | 1 |
| read-by | [agent:bob-cli-113.5--1][2] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-113.5--3][2] | Verify phase status and notes before staging master CI monitor and committing fix | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-113.5.md

<!-- sase:referenced-by:end -->
