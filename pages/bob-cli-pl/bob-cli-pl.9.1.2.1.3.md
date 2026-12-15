# Bead: bob-cli-pl.9.1.2.1.3 — Complete Bank and Area editor gestures

[Bead Pages](../README.md) / [bob-cli-pl.9.1.2.1](bob-cli-pl.9.1.2.1.md) / bob-cli-pl.9.1.2.1.3

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-pl.9.1.2` · **Assignee:** `bob-cli-pl.9.1.2.1.3` · **Size:** medium
**Created:** 2026-11-26 03:28:46 EST · **Closed:** 2026-11-26 08:34:46 EST
**Plan:** [202611/bank\_area\_arbitration\_repair.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bank_area_arbitration_repair.md)

## Description

bank-editor-routing: verify and repair nested Bank Setup, bare + Area Settings, Settings/chip focus, bank-first ==, and truthful bank where-marks.

## Notes

[2026-11-26T12:18:13Z · bob-cli-pl.9.1.2.1.3--3] PROPOSED FOLLOW-UP: The frontmatter-takeover offline self-test fails 17/18 on both the working tree and a clean bob-plugins HEAD c45a92b7dcb712ebf63610c53586447b9a8781cf: node --test scripts/test-obsidian-frontmatter-takeover-e2e.cjs; selfTest at scripts/obsidian-frontmatter-takeover-e2e-lib.cjs:1063 omits visible:true and activeInside:true from its modal fixture, so modalLifecycleFailures returns [modal root is not visible, focus is outside the modal]. No matching task bead exists. This is a clean-base harness fixture issue, not one of the scoped product gestures; left unchanged.

[2026-11-26T12:20:36Z · bob-cli-pl.9.1.2.1.3--3] PROPOSED FOLLOW-UP for docs owner: npm test and npm run validate stop at docs:inventory:check because docs/bob-ledger-tools.md and docs/index.md are stale. Reproduced unchanged on clean bob-plugins HEAD c45a92b7dcb712ebf63610c53586447b9a8781cf with npm run docs:inventory:check (exit 1). Docs are owned by open rollout phase bob-cli-pl.9.1.4; this editor phase left them untouched. node scripts/validate-manifests.mjs passes 12/12. No new bead created.

[2026-11-26T12:55:49Z · bob-cli-pl.9.1.2.1.3--3] PROPOSED FOLLOW-UP for CLI check owner: required ToolRun 1980d068ff915dd1737cae25457ac5ef failed with exit 101: 42 bob-obsidian --lib tests and 55 CLI tests failed. Representative failure: native::capture::block_diff::tests::annotate_drawer_lines_uses_after_snapshot_except_removed, stale drawer assertion. Reproduced unchanged on clean bob-cli HEAD 292d60c03fcf110db11c60fcb94cf63321ed6e15 with CARGO_TARGET_DIR=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws13-261126_070456/build cargo test -p bob-obsidian --lib native::capture::block_diff::tests::annotate_drawer_lines_uses_after_snapshot_except_removed -- --exact (exit 101). Existing tracker bob-cli-q5.2.1.4 note #1 records the same failure family. Outside this plugin phase; no new bead created.

[2026-11-26T12:58:54Z · bob-cli-pl.9.1.2.1.3--3] PROPOSED FOLLOW-UP: The required named  ToolRun 1980d068ff915dd1737cae25457ac5ef on bob-cli HEAD 292d60c03fcf110db11c60fcb94cf63321ed6e15 exited 101: 42 bob-obsidian lib tests and 55 CLI tests failed in broad capture/drawer behavior. Reproduced  on a clean worktree at that exact HEAD with 
running 1 test
test native::capture::block_diff::tests::annotate_drawer_lines_uses_after_snapshot_except_removed ... FAILED

failures:

---- native::capture::block_diff::tests::annotate_drawer_lines_uses_after_snapshot_except_removed stdout ----

thread 'native::capture::block_diff::tests::annotate_drawer_lines_uses_after_snapshot_except_removed' (284153) panicked at src/native/capture/block_diff.rs:708:9:
assertion `left == right` failed
  left: [None, Some(DrawerLineJson { title: "Notes", key: "NOTES", marker: Bold, empty: false }), None, None, None, Some(DrawerLineJson { title: "Ideas", key: "IDEAS", marker: Bold, empty: false }), None, Some(DrawerLineJson { title: "Empty", key: "EMPTY", marker: Bold, empty: true })]
 right: [None, Some(DrawerLineJson { title: "Notes", key: "NOTES", marker: Bold, empty: false }), None, Some(DrawerLineJson { title: "Stale", key: "STALE", marker: Bold, empty: false }), None, Some(DrawerLineJson { title: "Ideas", key: "IDEAS", marker: Bold, empty: false }), None, Some(DrawerLineJson { title: "Empty", key: "EMPTY", marker: Bold, empty: true })]
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace


failures:
    native::capture::block_diff::tests::annotate_drawer_lines_uses_after_snapshot_except_removed

test result: FAILED. 0 passed; 1 failed; 0 ignored; 0 measured; 8238 filtered out; finished in 0.01s (exit 101; identical Stale drawer assertion). Existing record: bob-cli-q5.2.1.4 note #1 tracks the same failure family and points to bob-cli-q9/q4/q7; no new bead created. Not related to this plugin-only phase.

## Dependencies

- **Depends on:** [bob-cli-pl.9.1.2.1.2](bob-cli-pl.9.1.2.1.2.md) ✓ · ⧖ 2026-11-26
- **Blocks:** [bob-cli-pl.9.1.2.1.4](bob-cli-pl.9.1.2.1.4.md) ✓ · ⧖ 2026-11-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-pl.9.1.2.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-pl.9.1.2.1.3.md) | [bob-cli-pl.9.1.2.1.3](bob-cli-pl.9.1.2.1.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@831ac79`](https://github.com/bobs-org/bob-plugins/commit/831ac794fe11d521dede8fbb24917920bb7fa3bf) | fix(ledger-tools): focus bank Area settings gestures | [bob-cli-pl.9.1.2.1.3](bob-cli-pl.9.1.2.1.3.md) | 2026-11-26 06:42:25 EST |
| bob-plugins | [`bob-plugins@c45a92b`](https://github.com/bobs-org/bob-plugins/commit/c45a92b7dcb712ebf63610c53586447b9a8781cf) | fix(ledger-tools): split Bank routing helper and cover bare plus route | [bob-cli-pl.9.1.2.1.3](bob-cli-pl.9.1.2.1.3.md) | 2026-11-26 07:00:31 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-pl.9.1.2.1.3--1][1] | Need phase scope, design file, and earlier notes before continuing | 1 |
| read-by | [agent:bob-cli-pl.9.1.2.1.3--2][1] | Review the assigned Bank editor-routing phase scope before continuing it | 1 |
| read-by | [agent:research.6h.cld][2] | Determine which bank/area arbitration fixes landed | 1 |
| read-by | [agent:research.6h.gem][3] | Audit exact done vs canceled status of every phase in canceled epics pl and q6 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-pl.9.1.2.1.3.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6h.cld/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6h.gem/README.md

<!-- sase:referenced-by:end -->
