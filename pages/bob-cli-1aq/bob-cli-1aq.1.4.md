# Bead: bob-cli-1aq.1.4 — Say when the bead's task is closed

[Bead Pages](../README.md) / [bob-cli-1aq.1](bob-cli-1aq.1.md) / bob-cli-1aq.1.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1aq--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1aq.md) · **Assignee:** `bob-cli-1aq.1.4` · **Size:** medium
**Created:** 2026-12-30 01:12:42 EST
**Plan:** [202612/bead\_task\_search.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bead_task_search.md)

## Description

closed_count: count closed matches on an Open miss in the four pickers sharing the scope cache, offer Command-X, then write the decision record if approved.

## Notes

[2026-12-30T19:42:21Z · bob-cli-1aq.1.4--1] Precommit verification passed (monitor vfn57fhejxtk). Real-vault release counts agreed with the Closed picker rows in all 60 comparisons per picker. Warm p95 against the 16 ms budget was 5.16 ms for Link to Task, 6.88 ms for Go To Tasks and 9.00 ms for Links To (6,595 rows each), and 2.25 ms for Linked From (746 editable rows). First background counts including index construction took 99–429 ms. Mac scratch bundle and typecheck-tests passed. Portable suite ran 4,201 tests with 2 skipped and 0 failures. All 450 docs tests and docs-check passed. Precommit CI https://github.com/bobs-org/bob-mac-capture/actions/runs/52816404728 passed both test shards, formatting, bundle, launch, install and scripts. Verified the current Mac tree matches 3575f53393db75216c506a49c87078f5b8926ea4. Awaiting --landed before closing.

## Dependencies

- **Depends on:** [bob-cli-1aq.1.2](bob-cli-1aq.1.2.md) ✓ · ⧖ 2026-12-30
- **Depends on:** [bob-cli-1aq.1.3](bob-cli-1aq.1.3.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1aq.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1aq.1.4.md) | [bob-cli-1aq.1.4](bob-cli-1aq.1.4.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e3eda07`](https://github.com/bobs-org/bob-cli/commit/e3eda07ca567ad7c9733fa29201268100d68ddc2) | docs(decisions): record how task search ranks and displays agent IDs | [bob-cli-1aq.1.4](bob-cli-1aq.1.4.md) | 2026-12-30 14:43:53 EST |
| bob-mac-capture | [`bob-mac-capture@84acdfe`](https://github.com/bobs-org/bob-mac-capture/commit/84acdfee8a29fb8157c22a5a3a6e07bee54ce36a) | feat(pickers): count closed matches when no open task matches | [bob-cli-1aq.1.4](bob-cli-1aq.1.4.md) | 2026-12-30 14:44:33 EST |
