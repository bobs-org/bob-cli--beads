# Bead: bob-cli-s9.17 — Lazy hidden-panel walk refresh in Mac Capture

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.17

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.17` · **Size:** medium
**Created:** 2026-11-30 10:22:04 EST · **Closed:** 2026-11-30 11:03:38 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

mac-walks: when walk_marks_lazy is accepted, record the superseding decision and make Mac Capture mark walk attention dirty on vault events while hidden and refresh on show; otherwise close without changes.

## Notes

[2026-11-30T15:36:35Z · bob-cli-s9.17] Verified: CaptureCore swift build --build-tests clean; 32 walk-attention portable tests pass (incl. WalkAttentionRefreshPolicyTests); mac scratch typecheck-tests PASS on all 4 test targets incl. new hidden-lazy test; just docs-test + check-scripts OK. Changed-file lint clean (zero warnings for the 3 edited Swift files); repo-wide portable-check lint stays red from pre-existing swift-format drift (untouched Package.swift and unrelated test files warn identically).

[2026-11-30T15:36:46Z · bob-cli-s9.17] PROPOSED FOLLOW-UP: bob-mac-capture just portable-check lint is red repo-wide on Linux from swift-format version drift (9353 warnings incl. untouched Package.swift); consider pinning the formatter version in CI/dev docs or normalizing the tree.

[2026-11-30T15:36:51Z · bob-cli-s9.17] macOS CI (exact-SHA full XCTest execution incl. new WalkAttentionStoreTests.testHiddenVaultChangesStayDirtyUntilShow) handed to monitor; close only after that watch reports green.

[2026-11-30T16:03:38Z · bob-cli-s9.17--1] walk_marks_lazy=yes implemented: WalkAttentionStore vaultDidChange marks dirty while hidden (no background bob walks scan), panelVisibilityDidChange(false) drops pending visible scan, show refreshes when dirty/missing/60s old; policy comment + docs/idle-agenda.md updated; tests show-panel-first + new testHiddenVaultChangesStayDirtyUntilShow. Verified: portable swift build --build-tests clean, 32 CaptureCore walk-attention tests pass, mac typecheck-tests.sh 4/4 pass, just docs-test + check-scripts pass, macOS CI run 46452886106 green on snapshot SHA 8b353b7278a99cc82f924a655fb0432227f19620 (base 0f81b5ccf60ff15577ae695f7e7287dc2acf2a68): lint/build/test/bundle/verify-plist/launch-smoke/install all ok. epic-symbols: none.

## Dependencies

- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.17](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.17.md) | [bob-cli-s9.17](bob-cli-s9.17.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`580e9b9`](https://github.com/bobs-org/bob-cli/commit/580e9b9c43375a633f1eb07cb366130a869cb1ca) | feat(decisions): record lazy hidden-panel walk refresh on show | [bob-cli-s9.17](bob-cli-s9.17.md) | 2026-11-30 10:38:23 EST |
| bob-mac-capture | [`bob-mac-capture@0f81b5c`](https://github.com/bobs-org/bob-mac-capture/commit/0f81b5ccf60ff15577ae695f7e7287dc2acf2a68) | feat(capture): refresh hidden walk marks lazily on show | [bob-cli-s9.17](bob-cli-s9.17.md) | 2026-11-30 10:39:00 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:gm][1] | Check phase decisions and scope for breaking-change review | 1 |
| read-by | [agent:gm.f0][2] | Follow-up risk review: check worker notes on in-progress phases for new breakage facts | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm.f0/README.md

<!-- sase:referenced-by:end -->
