# Bead: bob-cli-sm.2 — Calm fit banner and deduplicated warnings in Bob Mac Capture

[Bead Pages](../README.md) / [bob-cli-sm](README.md) / bob-cli-sm.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ii](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ii.md) · **Assignee:** `bob-cli-sm.2` · **Size:** medium
**Created:** 2026-12-01 09:55:55 EST · **Closed:** 2026-12-01 13:40:00 EST
**Plan:** [202612/bare\_start\_fits\_before\_next\_event.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bare_start_fits_before_next_event.md)

## Description

mac-fit-banner: decode default_fit, present it as a teal arrow.right.to.line banner with a Full 25m chip, extend status and notification copy, and stop the start card from printing warnings twice or under their own banners.

## Notes

[2026-12-01T16:11:11Z · bob-cli-sm.2] Progress: CaptureCore + panel + tests + docs done; portable-check green (lint exit 0 at baseline, swift build ok, 2969 tests 0 failures), docs-check passed. Remaining: mac scratch build, Scripts/macos-ci-check, push, master CI watch.

[2026-12-01T16:36:14Z · bob-cli-sm.2--1] GATE DIAGNOSIS w1r96p: both failures are environmental, no checkout change needed. (1) mac scratch: ./Scripts/bundle.sh PASSED on this exact tree (build complete, app signed); only `just typecheck-tests` failed with `zsh: command not found: just` — scratch mac lacks just. Re-run uses ./Scripts/typecheck-tests.sh directly (just is a thin wrapper). (2) precommit macos-ci-check run 46689430816 AND master CI run 46688360301 (same tree, HEAD e87ff0f1 == origin/master) both cancelled with zero steps: "job was not acquired by Runner of type hosted", GH macOS arm64 capacity. Tree clean, work committed+pushed as e87ff0f1; re-running portable-check + direct typecheck + fresh precommit gate, no push.

[2026-12-01T16:44:59Z · bob-cli-sm.2--1] GATES RE-RUN GREEN LOCALLY: portable-check exit 0 (2969 tests, 0 failures, 1 skipped); mac ./Scripts/typecheck-tests.sh exit 0 (all 4 test targets PASS, type-check only). No checkout change (tree still clean at e87ff0f1). Master CI 46688360301 rerun requested via gh run rerun --failed (was infra-cancelled, zero steps); now queued. Staged monitor g433sk covers fresh precommit macos-ci-check; its follow-up watches precommit + master rerun to green, checks epic-symbols, closes bead.

[2026-12-01T16:46:21Z · bob-cli-sm.2--1] WATCH STATUS: tree clean at e87ff0f1 == origin/master, epic-symbols clean, decisions:bare-start-fits-before-next-event record exists. portable-check green (2969 tests, 0 failures), mac typecheck-tests.sh green, bundle passed, docs-check passed. Master CI rerun 46688360301 still QUEUED (macOS runner capacity); fresh precommit pending via staged monitor g433sk. NOT closing: master + precommit must be green first. No code change, no push (nothing to push).

[2026-12-01T17:09:42Z · bob-cli-sm.2--2] GATE DIAGNOSIS g433sk: portable-check GREEN (2969 tests, 1 skipped, 0 failures); mac ./Scripts/typecheck-tests.sh GREEN (all 4 targets PASS, Build complete); precommit macos-ci-check FAILED on infra only — run 46696260106 queued ~900s then workflow failed with zero macOS steps, empty failed-job logs (GH hosted macOS arm64 capacity, same as runs 46689430816/46688360301). Tree clean at e87ff0f1 == origin/master, no code change, no push, NOT closing. Master CI 46688360301 currently in_progress. Next: fresh precommit macos-ci-check only.

[2026-12-01T18:40:00Z · bob-cli-sm.2--5] sm.2 green on HEAD 6f8df668 == origin/master (linked checkout clean, nothing to push). portable-check GREEN in monitor 0msajwr3bwfx (2976 tests, 1 skipped, 0 failures). docs-check GREEN (449 passed, 1 skipped). mac scratch bundle.sh PASSED + typecheck-tests.sh GREEN per notes #2-3 (all 4 targets PASS); precommit 46709241156 success on current-tree snapshot re-validated Build/Bundle. precommit CI 46709241156 success (all required macOS steps passed, branch deleted). master CI 46705486551 success on 6f8df668. epic-symbols clean (no entries).

## Dependencies

- **Depends on:** [bob-cli-sm.1](bob-cli-sm.1.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sm.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sm.2.md) | [bob-cli-sm.2](bob-cli-sm.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@e87ff0f`](https://github.com/bobs-org/bob-mac-capture/commit/e87ff0f1711c85848c1cacc6f2b717de4add884c) | feat(capture): fit default-length starts before the next event in Mac panel | [bob-cli-sm.2](bob-cli-sm.2.md) | 2026-12-01 11:12:24 EST |
