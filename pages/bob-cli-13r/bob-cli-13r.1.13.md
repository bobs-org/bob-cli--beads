# Bead: bob-cli-13r.1.13 — Fill in and preview the answer in Mac Capture

[Bead Pages](../README.md) / [bob-cli-13r.1](bob-cli-13r.1.md) / bob-cli-13r.1.13

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13r.plan.md) · **Assignee:** `bob-cli-13r.1.13` · **Size:** medium
**Created:** 2026-12-22 20:33:29 EST · **Closed:** 2026-12-23 12:27:35 EST
**Plan:** [202612/question\_tasks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_tasks.md)

## Description

mac-draft: apply Bob's draft edit on Return, preview the record, and draw the answer row in Bob Mac Capture.

## Notes

[2026-12-23T12:33:37Z · bob-cli-13r.1.13] Work is written and rebased; the macOS precommit gate is running. bob-cli: preview rows carry answer.text (additive JSON, no grammar bump). bob-mac-capture: Return applies question_close.draft_edit as one undo step, preview shows the record and the A mark. Local checks passed: just lint (before the rebase), lib 11063, cli 5669, other test targets, docs-check in both repos, portable-check, Mac scratch bundle and typecheck-tests. Dry-run benchmark: no measurable change. Still to do: precommit gate green, land both repos, macos-ci-check --landed green, close.

[2026-12-23T17:27:35Z · bob-cli-13r.1.13--4] Landed: bob-mac-capture c706f11a (question-answer panel) and bob-cli d3a209c51 (answer.text on preview rows, additive JSON).
Mac: macos-ci-check --landed is green on 7f81b07d, run 51374438302: build, both test shards, lint, bundle, launch smoke test and install. The job for c706f11a itself (run 51371033343) never got a runner; 7f81b07d adds only Scripts/macos-ci-check, its tests and docs/develop/ci.md, so the Swift files are the same. The capture-question PNGs from the pre-landing gate (run 51353732585) looked right in light and dark.
bob-cli: all six Linux CI jobs passed on d3a209c51 (run 51370903373). Release run 51373000827 ran the macOS tests on the same commit to the end: every question_drafts, block_diff, task_blocks and task_answer test passed. That run is still red, from two failures this bead did not cause: question_filing::check_lists_what_filing_can_repair (note 3 on bob-cli-13r.1) and unresolved_links::each_target_and_id_is_reported_once_in_draft_order (bob-cli-14e). Its release job was skipped.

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

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13r.1.13--2][1] | Continuing this bead: confirm scope before landing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13r.1.13.md

<!-- sase:referenced-by:end -->
