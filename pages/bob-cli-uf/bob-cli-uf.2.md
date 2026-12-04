# Bead: bob-cli-uf.2 — Mac Capture: make the restored item-start aliases the default

[Bead Pages](../README.md) / [bob-cli-uf](README.md) / bob-cli-uf.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.68.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.68.final.w0.md) · **Assignee:** `bob-cli-uf.2` · **Size:** medium
**Created:** 2026-12-04 12:46:06 EST · **Closed:** 2026-12-04 14:40:31 EST
**Plan:** [202612/item\_start\_alias\_restore.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/item_start_alias_restore.md)

## Description

mac: flip fake-bob, fixtures, tests, comments, and mounted docs to the restored default while keeping grammar-43 compatibility, add Ctrl+[ to the modifier-alias opener restore, and apply the tip_reset ledger branch.

## Notes

[2026-12-04T19:40:31Z · bob-cli-uf.2--1] Mac Capture item-start restore landed and verified: just portable-check 3082 tests 0 failures; just docs-check passed; Scripts/macos-ci-check passed (snapshot 7f3645a, run 47402887615); exact-SHA macOS CI green on 36ddf4ed2102bfacf10700a7c8ed85faeb1d02cc (CI run 47402817333, job macOS 26 SwiftPM success: lint, build, test, bundle, launch smoke, install). Commit feat(mac-capture): document and test item-start . for @ and \ for # is on origin/master. No leftover --epic-symbol entries. Mac scratch typecheck skipped (SSH timeout); waived after exact-SHA CI green.

## Dependencies

- **Depends on:** [bob-cli-uf.1](bob-cli-uf.1.md) ✓ · ⧖ 2026-12-04

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-uf.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uf.2.md) | [bob-cli-uf.2](bob-cli-uf.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@36ddf4e`](https://github.com/bobs-org/bob-mac-capture/commit/36ddf4ed2102bfacf10700a7c8ed85faeb1d02cc) | feat(mac-capture): document and test item-start . for @ and \\ for # | [bob-cli-uf.2](bob-cli-uf.2.md) | 2026-12-04 13:55:09 EST |
