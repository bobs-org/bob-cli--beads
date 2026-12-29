# Bead: bob-cli-19i.1.3 — Bob Mac Capture paints the REF mark

[Bead Pages](../README.md) / [bob-cli-19i.1](bob-cli-19i.1.md) / bob-cli-19i.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19i--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19i.md) · **Assignee:** `bob-cli-19i.1.3` · **Size:** small
**Created:** 2026-12-28 11:12:58 EST · **Closed:** 2026-12-28 12:53:08 EST
**Plan:** [202612/ref\_review\_group.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_review_group.md)

## Description

mac: give the ref tier its color in the idle agenda's s mark, with tests and a verified macOS CI run.

## Notes

[2026-12-28T16:44:00Z · bob-cli-19i.1.3] PROPOSED FOLLOW-UP: Fix CaptureRecordTests.testGeneratedRecordParseFixturesHaveDisjointSpans on Swift 6.4 Linux — in bob-mac-capture Tests/CaptureCoreTests/CaptureRecordTests.swift:149, fixtureURL(".").deletingLastPathComponent() resolves to Tests/ instead of Tests/Fixtures/ under swift-6.4-RELEASE Foundation on Linux because appendingPathComponent(".") normalizes away "."; fails with 0 fixtures found on untouched base code.

[2026-12-28T17:53:08Z · bob-cli-19i.1.3--2] Landed bob-mac-capture commit 1035dfcb8838bba060a8a3f172d0dc4b0d5a71d4 on origin/master (`feat(agenda): paint the REF review group in the PRE cyan`): mapped `ref` to the cyan tone (`#00bfbc` light / `#53dfdd` dark) in `WalkAttentionTone`, added tone and presentation tests (including asserting retired `references` returns `nil`), and updated `docs/idle-agenda.md`. Verified: `just portable-check` (RefsCoreTests 639/639, CaptureCoreTests 3479 passed + 1 pre-existing Swift 6.4 Linux failure recorded as PROPOSED FOLLOW-UP, focused WalkAttention 67/67), `just docs-check` (10/10 gates, 449 passed), pre-landing `Scripts/macos-ci-check` green (monitor `nj47b7j35vax`, Actions run `52341168237`, SHA `b493717031ce1c29cb4494df2ab2c58ebe29ea97`), and post-push `Scripts/macos-ci-check --landed` exited 0 (monitor `rfq9bywvp6gf`, tree `0338b1b5697e567c6f5cbc65f016ea7a45eac433` matched verified pre-landing run `52341168237`; caveat: tree-match covers the files only and does not verify the landed commit's bundle stamp, which master CI run `52350347556` still checks).

## Dependencies

- **Blocks:** [bob-cli-19i.1.5](bob-cli-19i.1.5.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-19i.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19i.1.3.md) | [bob-cli-19i.1.3](bob-cli-19i.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@1035dfc`](https://github.com/bobs-org/bob-mac-capture/commit/1035dfcb8838bba060a8a3f172d0dc4b0d5a71d4) | feat(agenda): paint the REF review group in the PRE cyan | [bob-cli-19i.1.3](bob-cli-19i.1.3.md) | 2026-12-28 12:43:26 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19i.1.3--1][1] | Verify bead state and notes before landing bob-mac-capture | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19i.1.3.md

<!-- sase:referenced-by:end -->
