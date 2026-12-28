# Bead: bob-cli-195.1.3 — Accept closes waiting tasks, and reports get the label

[Bead Pages](../README.md) / [bob-cli-195.1](bob-cli-195.1.md) / bob-cli-195.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-195.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-195.plan.md) · **Assignee:** `bob-cli-195.1.3` · **Size:** medium
**Created:** 2026-12-27 23:04:02 EST · **Closed:** 2026-12-28 02:47:52 EST
**Plan:** [202612/closed\_after\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/closed_after_links.md)

## Description

agents: make bob agents accept finish waiting tasks in its own locked change, and add highlights.report_task_relation so bob ref create -R labels a report's reading task, with a plain link for question tasks and bad settings.

## Notes

[2026-12-28T07:39:13Z · bob-cli-195.1.3] PROPOSED FOLLOW-UP: Use native::test_stub::write_executable_stub for the Git shim in src/native/vault_rewrite/locked_tests.rs:483 — a_commit_that_reports_an_error_still_counts failed at line 498 with Text file busy (os error 26) running git rev-parse in check ecee35151f9cbcbfea542b3ac00e4b3d, then passed unchanged in ed10a4007a6f7d4e91cb316f8589171b. Same in-place executable race as closed bob-cli-5l.

[2026-12-28T07:47:52Z · bob-cli-195.1.3] Verified Accept closes waiting tasks under the existing lock after the bound task, including embedded chains, shared close minutes, held reasons, human and JSON output, and interrupted write plus retry. Verified ref create -R labels direct and queued reports, leaves questions plain, warns once on invalid or immediate labels and keeps new reports open for Done tasks. Updated docs and help. Full sase tool run check ed10a4007a6f7d4e91cb316f8589171b passed unchanged (18,684 passed, 6 ignored), docs-check passed (449 passed, 1 skipped), and the unchanged chezmoi hook passed all 31 tests. No epic symbols remain.

## Dependencies

- **Depends on:** [bob-cli-195.1.1](bob-cli-195.1.1.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-195.1.6](bob-cli-195.1.6.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-195.1.8](bob-cli-195.1.8.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-195.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-195.1.3/README.md) | [bob-cli-195.1.3](bob-cli-195.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`1108674`](https://github.com/bobs-org/bob-cli/commit/11086746671a1710776a23ed0f9910409ea2cb64) | feat(agents): finish waiting tasks on accept and label report links | [bob-cli-195.1.3](bob-cli-195.1.3.md) | 2026-12-28 02:49:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-195.1.3][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-195.1.3/README.md

<!-- sase:referenced-by:end -->
