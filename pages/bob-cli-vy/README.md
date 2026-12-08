# Bead: bob-cli-vy — Capture panel Command-Shift-Return copies new tasks' text

[Bead Pages](../README.md) / bob-cli-vy

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.i5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.i5.md) · **Assignee:** `bob-cli-vy.land`
**Created:** 2026-12-08 11:02:18 EST
**Plan:** [202612/capture\_copy\_task\_text.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_copy_task_text.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_copy_task_text.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_copy_task_text.md

<!-- sase:links:end -->

## Description

Command-Shift-Return in the capture panel captures the draft like Return, refuses drafts that create no task, and then copies each new task's text, rendered by bob from Bryan's configured capture.copy_template, to the clipboard.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-vy.1](bob-cli-vy.1.md) | bob capture -y/--copy-text contract and Bryan's config key | ✓ closed | medium | 2026-12-08 | 1 | 2 |
| [bob-cli-vy.2](bob-cli-vy.2.md) | Bob Mac Capture binds Command-Shift-Return to submit and copy | ◐ in_progress | medium | 2026-12-08 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vy: Capture panel Command-Shift-Return copies new tasks' text [in_progress]"]
    n1["bob-cli-vy.1: bob capture -y/--copy-text contract and Bryan's config key [closed]"]
    n2["bob-cli-vy.2: Bob Mac Capture binds Command-Shift-Return to submit and copy [in_progress]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vy.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vy.1/README.md) | [bob-cli-vy.1](bob-cli-vy.1.md) | 2 |
| [bbugyi200.apollo.bob-cli-vy.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vy.2/README.md) | [bob-cli-vy.2](bob-cli-vy.2.md) | 0 |
| [bbugyi200.apollo.bob-cli-vy.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vy.land/README.md) | [bob-cli-vy](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`36daa4e`](https://github.com/bobs-org/bob-cli/commit/36daa4eb89d560375480bf315ffd255072ce1927) | feat(capture): add -y/--copy-text and capture.copy\_template | [bob-cli-vy.1](bob-cli-vy.1.md) | 2026-12-08 12:37:48 EST |
| chezmoi | [`chezmoi@b588d61`](https://github.com/bbugyi200/dotfiles/commit/b588d6172ae57b58d179c4aef45ad50b878c9aa7) | feat(bob): set capture.copy\_template for Command-Shift-Return | [bob-cli-vy.1](bob-cli-vy.1.md) | 2026-12-08 12:38:31 EST |
