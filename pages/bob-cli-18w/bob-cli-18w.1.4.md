# Bead: bob-cli-18w.1.4 — Prove the Mac prompt on nested rows

[Bead Pages](../README.md) / [bob-cli-18w.1](bob-cli-18w.1.md) / bob-cli-18w.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-18w.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-18w.plan.md) · **Assignee:** `bob-cli-18w.1.4` · **Size:** small
**Created:** 2026-12-27 13:49:17 EST · **Closed:** 2026-12-27 19:53:18 EST
**Plan:** [202612/nested\_block\_ids.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/nested_block_ids.md)

## Description

mac-prompt: record the new bob answers as fixtures and test that the capture panel's ID prompt names the nested row itself, with no new parser in Swift.

## Notes

[2026-12-27T23:52:37Z · bob-cli-18w.1.4] PROPOSED FOLLOW-UP: Pin or modernize the legacy Mac list fixture generator — in an isolated copy, Scripts/generate-list-fixtures.sh accepts bob-cli f227f5576 as its source, clears list-*.json outputs and exits 2 on the old s:2 dry run before validating. Its nested-caret assertion also requires the grammar 6 owner edit. Preserve those historical compatibility cases separately from current recordings and validate before replacing files.

[2026-12-28T00:53:18Z · bob-cli-18w.1.4--2] Landed bob-mac-capture 7eeaa7654d6b5b77ca7bed61dee4d54e5f47b821 (fix(capture): name nested rows in the block ID picker). Verified HEAD and origin/master at that commit with all 14 parse and completion fixtures present. All 14 reproduced with bob-cli f227f5576 and replayed byte-for-byte by fake-bob. Hosted tests confirm Return after ^ names and edits just the nested row in six cases, while : still targets the owning task. Swift uses the edit supplied by Bob. Scripts/macos-ci-check --landed exited 0 (monitor kazt1k0pgbq5) via verified identical tree 5e4023186caea63c81db6f6871cb035eb72eee3e with pre-landing SHA 679cb72b73d05e34fce2d63adf5ed2e68ff0ef99, https://github.com/bobs-org/bob-mac-capture/actions/runs/52192256340. Independently confirmed empty Git diff against the CI snapshot. Master CI checks the landed bundle stamp separately. Portable suite 4116 tests, 2 skipped, 0 failures. Scratch Mac bundle and test typecheck passed, script tests 199 passed, docs 449 passed and 1 skipped. Post-push epic-symbols reported no entries.

## Dependencies

- **Blocks:** [bob-cli-18w.1.12](bob-cli-18w.1.12.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [bob-cli-18w.1.3](bob-cli-18w.1.3.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-18w.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-18w.1.4.md) | [bob-cli-18w.1.4](bob-cli-18w.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@7eeaa76`](https://github.com/bobs-org/bob-mac-capture/commit/7eeaa7654d6b5b77ca7bed61dee4d54e5f47b821) | fix(capture): name nested rows in the block ID picker | [bob-cli-18w.1.4](bob-cli-18w.1.4.md) | 2026-12-27 19:50:00 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-18w.1.4--1][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-18w.1.4.md

<!-- sase:referenced-by:end -->
