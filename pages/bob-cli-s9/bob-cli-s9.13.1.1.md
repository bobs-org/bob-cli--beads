# Bead: bob-cli-s9.13.1.1 — Private real-Obsidian gesture profiler

[Bead Pages](../README.md) / [bob-cli-s9.13.1](bob-cli-s9.13.1.md) / bob-cli-s9.13.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.13](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.md) · **Assignee:** `bob-cli-s9.13.1.1` · **Size:** medium
**Created:** 2026-11-30 10:34:24 EST · **Closed:** 2026-11-30 12:48:54 EST
**Plan:** [202611/obsidian\_performance\_harness.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/obsidian_performance_harness.md)

## Description

profiler: build a private scratch-vault runner, verified gesture matrix, early instrumentation, and sanitized CPU attribution reports in bob-plugins.

## Notes

[2026-11-30T17:48:54Z · bob-cli-s9.13.1.1--2] Private real-Obsidian gesture profiler landed in bob-plugins as scripts/obsidian-perf.cjs plus support, instrumentation, offline tests, and the private synthetic-vault smoke. package.json test:unit now includes scripts/test-obsidian-perf.cjs. The runner copies a 0700 scratch vault, sandboxes with bwrap --unshare-net --dev /dev, launches Snap Electron under xvfb-run, injects early CDP instrumentation, measures the three-scenario matrix, and deletes private scratch including on error.

Verification:
- node --test scripts/test-obsidian-perf.cjs: 17/17 pass
- node scripts/test-obsidian-perf-smoke.cjs: PASS — three scenarios (all-enabled, without-metadata-menu-and-copy-chips, third-party-only), schema v1, gesture postconditions, sentinel/private-path sanitizer. Incomplete hooks reported: editorExtensions, viewPluginFactory. Smoke used --runs 1 --warmups 0 under xvfb-run against /snap/obsidian/current/app/obsidian.
- npm run build: generated bundles unchanged
- npm test: build-plugins --check (9 plugins), docs:inventory:check, unit 10631 tests / 10627 pass / 0 fail / 4 skipped, perf 28/28 pass
- npm run validate: 12/12 plugin manifests valid

Host launch fixes required for this machine: Snap spawn EACCES without a writable /dev (stdio ignore); Chromium UNIX singleton socket >107 bytes when scenario ids plus profile/scoped_dirXXXXXX were nested under a long TMPDIR. Private roots now live under /tmp with short on-disk scenario dirs s1/s2/s3; public scenario ids are unchanged.

bob plugins sync --repo <opened-bob-plugins> --no-pull refused overwrite of bob-ledger-tools and bob-mail deployed from an uncommitted build at workspace bob-cli_17 (stamp 1c01e1a, 2026-11-30T15:50:29Z). git fetch shows 1c01e1a and later plugin commits on origin/master; this checkout is behind 6. Agent 1ib--2 is still RUNNING in workspace 17, and no commit holds the stamped bundle byte for byte. Did not pass -F. Remaining managed plugins were already up to date. Profiler changes are scripts-only.

Git dirty set is only the intended files: package.json (test:unit append of scripts/test-obsidian-perf.cjs) and untracked scripts/obsidian-perf.cjs, obsidian-perf-support.cjs, obsidian-perf-instrumentation.cjs, test-obsidian-perf.cjs, test-obsidian-perf-smoke.cjs.

Did not close parent bob-cli-s9.13.1 or higher ancestors. epic-symbols on this phase: none.

PROPOSED FOLLOW-UP: time open_today and switch_note through the public quick-switcher command path; the passing smoke times leaf.openFile first and uses switcher only as a fallback.
PROPOSED FOLLOW-UP: close_task tries Ctrl+Enter, then task-status-cycler/editor checklist commands, then an editor.setValue rewrite because claimReviewWalkCtrlEnter swallows vim Ctrl+Enter on PRE rows; the smoke asserts a closed checkbox, not which writer produced it.
PROPOSED FOLLOW-UP: document profiler commands, isolation limits, and incomplete hooks in docs/develop/validation.md during evidence (bob-cli-s9.13.1.3).
PROPOSED FOLLOW-UP: retry bob plugins sync after 1ib--2 lands the workspace-17 ledger-tools/mail deploy; do not -F while that uncommitted vault stamp remains.

## Dependencies

- **Blocks:** [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.13.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.1.md) | [bob-cli-s9.13.1.1](bob-cli-s9.13.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@1669f4a`](https://github.com/bobs-org/bob-plugins/commit/1669f4aad128c2cda3cb636ac9a9a0c32f033467) | feat(obsidian-perf): add private real-Obsidian gesture profiler | [bob-cli-s9.13.1.1](bob-cli-s9.13.1.1.md) | 2026-11-30 12:56:00 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.13.1.1--2][1] | Reread assigned phase bead before continuing smoke rerun and close-out | 7 |
| read-by | [agent:bob-cli-s9.13.1.3--1][2] | Need profiler phase notes for editor-focus contract | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--1][3] | Verify original private gesture profiler scope and all child notes | 1 |
| read-by | [agent:gm.f0][4] | Follow-up risk review: these sub-phases were created after the first report; check for new breakage risk | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.3.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm.f0/README.md

<!-- sase:referenced-by:end -->
