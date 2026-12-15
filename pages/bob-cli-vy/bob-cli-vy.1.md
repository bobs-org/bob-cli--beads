# Bead: bob-cli-vy.1 — bob capture -y/--copy-text contract and Bryan's config key

[Bead Pages](../README.md) / [bob-cli-vy](README.md) / bob-cli-vy.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.i5` · **Assignee:** `bob-cli-vy.1` · **Size:** medium
**Created:** 2026-12-08 11:02:18 EST · **Closed:** 2026-12-08 12:36:23 EST
**Plan:** [202612/capture\_copy\_task\_text.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_copy_task_text.md)

## Description

bob-copy-text: add capture.copy_template (Copy card grammar), the -y/--copy-text flag that refuses task-less drafts before writing and returns per-task rendered text in copy_text, docs, tests, bench evidence, and Bryan's chezmoi config key.

## Notes

[2026-12-08T17:36:23Z · bob-cli-vy.1] Verified capture.copy_template + -y/--copy-text: four refusals (unset/invalid/needs_task/needs_block_id) fire before write; JSON always includes copy_text.supported and -y adds template+texts[]; human ⧉ lines; 12/12 CLI copy_text tests; 11/11 note_pull goldens with additive copy_text; json_success_shape_is_stable; docs-check; clippy+fmt; dry-run A/B vs HEAD p50 under 20%; chezmoi capture.copy_template set. missing_block_id=refuse. Bob never writes the clipboard. No leftover --epic-symbol entries.

## Dependencies

- **Blocks:** [bob-cli-vy.2](bob-cli-vy.2.md) ✓ · ⧖ 2026-12-08

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vy.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vy.1/README.md) | [bob-cli-vy.1](bob-cli-vy.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`36daa4e`](https://github.com/bobs-org/bob-cli/commit/36daa4eb89d560375480bf315ffd255072ce1927) | feat(capture): add -y/--copy-text and capture.copy\_template | [bob-cli-vy.1](bob-cli-vy.1.md) | 2026-12-08 12:37:48 EST |
| chezmoi | [`chezmoi@b588d61`](https://github.com/bbugyi200/dotfiles/commit/b588d6172ae57b58d179c4aef45ad50b878c9aa7) | feat(bob): set capture.copy\_template for Command-Shift-Return | [bob-cli-vy.1](bob-cli-vy.1.md) | 2026-12-08 12:38:31 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vy.1][1] | Need phase scope, notes, and whether earlier remainder remains | 6 |
| read-by | [agent:bob-cli-vy.land--1][2] | Re-read the benchmark phase evidence and follow-up state before closeout | 1 |
| read-by | [agent:bob-cli-vy.land--2][2] | Recheck the closed CLI phase requirements before epic closeout | 1 |
| read-by | [agent:bob-cli-vy.land--3][2] | Verify phase 1 evidence and outstanding acceptance items for copy-text closeout | 1 |
| read-by | [agent:bob-cli-vy.land--4][2] | Need to verify phase-1 requirements and prior acceptance notes before epic closeout | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vy.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vy.land.md

<!-- sase:referenced-by:end -->
