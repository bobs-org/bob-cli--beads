# Bead: bob-cli-sd.10 — Enable moving labels in chezmoi and verify end to end

[Bead Pages](../README.md) / [bob-cli-sd](README.md) / bob-cli-sd.10

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ic](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ic.md) · **Assignee:** `bob-cli-sd.10` · **Size:** small
**Created:** 2026-11-30 13:04:36 EST
**Plan:** [202611/closing\_labels\_move\_dependents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/closing_labels_move_dependents.md)

## Description

enable: after every surface ships, switch superseded by, implemented by, verified by (and duplicate of when accepted) to dependents: move in chezmoi, apply it, verify each surface on a scratch vault, and land accepted memory changes.

## Notes

[2026-12-02T02:37:44Z · bob-cli-sd.10] Enable gate blocked: installed bob 0.6.0 on athena (tagged 2026-11-22, 328 commits behind HEAD) parses dependents:move config (relations list reports moves_dependents) but has no `bob task relate` subcommand, so the flip must wait for the daily release train to ship sd.5+sd.6. Deployed Obsidian plugins already carry the feature (nav taskRelate delegation, ledger taskRelate API, MOVED chips in nav/ledger/cycler; deployed builds match or supersede source master). Mac unreachable over tailnet SSH (timed out), skipped per plan. Workspace-binary verification on scratch-vault harnesses passes: capture relations_dependents 32/32, task_relate 21/21, relations incl. ⛓ cue 90/90. Glossary triplication reconciled to two sentences under memory_glossary_task_relation=yes. DO NOT flip chezmoi until `bob task relate --help` exits 0 on the installed bob; then convert superseded by/implemented by/verified by/duplicate of to dependents:move, run chezmoi update -a --force, and verify each surface on a scratch vault.

## Dependencies

- **Depends on:** [bob-cli-sd.5](bob-cli-sd.5.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-sd.6](bob-cli-sd.6.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-sd.7](bob-cli-sd.7.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-sd.8](bob-cli-sd.8.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-sd.9](bob-cli-sd.9.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.10/README.md) | [bob-cli-sd.10](bob-cli-sd.10.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e834914`](https://github.com/bobs-org/bob-cli/commit/e83491481cfb38bdb31e4080821525305f86b6d0) | docs(glossary): reconcile dependents-move paragraphs into one statement | [bob-cli-sd.10](bob-cli-sd.10.md) | 2026-12-01 21:38:50 EST |
