# Bead: bob-cli-xr.3 — Stamp the Mac app bundle with its commit

[Bead Pages](../README.md) / [bob-cli-xr](README.md) / bob-cli-xr.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.97.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.97.plan.md) · **Assignee:** `bob-cli-xr.3` · **Size:** small
**Created:** 2026-12-13 15:54:42 EST · **Closed:** 2026-12-13 16:52:59 EST
**Plan:** [202612/version\_identity.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/version_identity.md)

## Description

mac-stamp: add Scripts/build-version, write the identity into the copied Info.plist before signing, and assert it in macOS CI.

## Notes

[2026-12-13T21:52:59Z · bob-cli-xr.3--1] Verified mac-stamp on bob-mac-capture f4145d4c (tree 27e7ba96): Scripts/build-version, bundle.sh plist stamp, CI fetch-depth 0, Verify plist. just check-scripts and docs-check passed; scratch unstamped bundle on the Mac; portable-check 3376 tests 0 failures; macos-ci-check snapshot d4bfa35c (same tree) green including Verify plist; origin/master SHA f4145d4c macOS 26 SwiftPM run 49165620821 success including Verify plist and signature. No leftover --epic-symbol entries. Parent epic left open.

## Dependencies

- **Blocks:** [bob-cli-xr.4](bob-cli-xr.4.md) ◐ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-xr.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-xr.3.md) | [bob-cli-xr.3](bob-cli-xr.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@f4145d4`](https://github.com/bobs-org/bob-mac-capture/commit/f4145d4c2bbbbb3a4f2d5faf3db63e3e77274a49) | feat(mac): stamp the app bundle with its commit | [bob-cli-xr.3](bob-cli-xr.3.md) | 2026-12-13 16:22:36 EST |
