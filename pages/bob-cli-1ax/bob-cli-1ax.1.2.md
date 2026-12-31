# Bead: bob-cli-1ax.1.2 — Marks in capture previews

[Bead Pages](../README.md) / [bob-cli-1ax.1](bob-cli-1ax.1.md) / bob-cli-1ax.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1ax--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.md) · **Assignee:** `bob-cli-1ax.1.2` · **Size:** medium
**Created:** 2026-12-29 23:10:15 EST · **Closed:** 2026-12-30 15:29:56 EST
**Plan:** [202612/capture\_panel\_task\_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_task_marks.md)

## Description

previews: add marks to ledger rows, task cards, task blocks, new tasks, and offers in the capture dry run, within the preview budget.

## Notes

[2026-12-30T13:38:42Z · bryanbugyi34@gmail.com] NO COMMIT (unexplained): ended at --mon-2 stopped (no --next) (agent bob-cli-1ax.1.2--mon-2)

[2026-12-30T15:34:39Z · bryanbugyi34@gmail.com] Start from the attached diff (`previews-rescue.diff`). It contains all 48 changed files from the previous `bob-cli-1ax.1.2` run that was stopped during its last `just check`, so it is unverified. Its base commit is `c7e905110`. Apply it with `git apply --3way` (on `3e40f4ec4`, only `docs/develop/capture-performance.md` did not apply cleanly). Review the code against the phase scope, then run `just check`. One agent can finish what is left, so no child epic is needed.

🔒 previews-rescue.diff

[2026-12-30T20:29:56Z · bob-cli-1ax.1.2--2] Closed by explicit `sase stitch create -B close` after create_commit landed 525aa8ab5 ("feat(capture): add task marks to capture previews"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-1ax.1.2` if more work remains.

## Attachments

- 🔒 previews-rescue.diff · text/plain · 226.037 KiB (private attachment)

## Dependencies

- **Depends on:** [bob-cli-1ax.1.1](bob-cli-1ax.1.1.md) ✓ · ⧖ 2026-12-29
- **Blocks:** [bob-cli-1ax.1.6](bob-cli-1ax.1.6.md) ◐ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1ax.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.1.2.md) | [bob-cli-1ax.1.2](bob-cli-1ax.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`525aa8a`](https://github.com/bobs-org/bob-cli/commit/525aa8ab516fdfa1c6131a202cd9ca0c19d78c8e) | feat(capture): add task marks to capture previews | [bob-cli-1ax.1.2](bob-cli-1ax.1.2.md) | 2026-12-30 15:29:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1ax.1.2--2][1] | Verify bead scope and commit message details before sase final submit | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.1.2.md

<!-- sase:referenced-by:end -->
