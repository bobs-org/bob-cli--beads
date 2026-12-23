# Bead: bob-cli-13r.1.13 — Fill in and preview the answer in Mac Capture

[Bead Pages](../README.md) / [bob-cli-13r.1](bob-cli-13r.1.md) / bob-cli-13r.1.13

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13r.plan.md) · **Assignee:** `bob-cli-13r.1.13` · **Size:** medium
**Created:** 2026-12-22 20:33:29 EST
**Plan:** [202612/question\_tasks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_tasks.md)

## Description

mac-draft: apply Bob's draft edit on Return, preview the record, and draw the answer row in Bob Mac Capture.

## Notes

[2026-12-23T12:33:37Z · bob-cli-13r.1.13] Work is written and rebased; the macOS precommit gate is running. bob-cli: preview rows carry answer.text (additive JSON, no grammar bump). bob-mac-capture: Return applies question_close.draft_edit as one undo step, preview shows the record and the A mark. Local checks passed: just lint (before the rebase), lib 11063, cli 5669, other test targets, docs-check in both repos, portable-check, Mac scratch bundle and typecheck-tests. Dry-run benchmark: no measurable change. Still to do: precommit gate green, land both repos, macos-ci-check --landed green, close.

## Dependencies

- **Depends on:** [bob-cli-13r.1.7](bob-cli-13r.1.7.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13r.1.13](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13r.1.13.md) | [bob-cli-13r.1.13](bob-cli-13r.1.13.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d3a209c`](https://github.com/bobs-org/bob-cli/commit/d3a209c5144b290bedca4e54dea96b8242a7a010) | feat(capture): say which preview row holds a task answer | [bob-cli-13r.1.13](bob-cli-13r.1.13.md) | 2026-12-23 10:37:01 EST |
| bob-mac-capture | [`bob-mac-capture@c706f11`](https://github.com/bobs-org/bob-mac-capture/commit/c706f11a2c1ed6c09e748956e83c87a67946e816) | feat(capture): fill in and preview question answers before finishing them | [bob-cli-13r.1.13](bob-cli-13r.1.13.md) | 2026-12-23 10:37:39 EST |
