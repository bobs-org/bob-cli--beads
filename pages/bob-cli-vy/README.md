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

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_copy_task_text.md

<!-- sase:links:end -->

## Description

Command-Shift-Return in the capture panel captures the draft like Return, refuses drafts that create no task, and then copies each new task's text, rendered by bob from Bryan's configured capture.copy_template, to the clipboard.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-vy.1](bob-cli-vy.1.md) | bob capture -y/--copy-text contract and Bryan's config key | ✓ closed | medium | 2026-12-08 | 1 | 1 |
| [bob-cli-vy.2](bob-cli-vy.2.md) | Bob Mac Capture binds Command-Shift-Return to submit and copy | ◐ in_progress | medium | 2026-12-08 | 1 | 5 |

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
| [bbugyi200.apollo.bob-cli-vy.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vy.1/README.md) | [bob-cli-vy.1](bob-cli-vy.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-vy.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vy.2.md) | [bob-cli-vy.2](bob-cli-vy.2.md) | 5 |
| [bbugyi200.apollo.bob-cli-vy.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vy.land/README.md) | [bob-cli-vy](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`36daa4e`](https://github.com/bobs-org/bob-cli/commit/36daa4eb89d560375480bf315ffd255072ce1927) | feat(capture): add -y/--copy-text and capture.copy\_template | [bob-cli-vy.1](bob-cli-vy.1.md) | 2026-12-08 12:37:48 EST |
| bob-cli | [`982ae29`](https://github.com/bobs-org/bob-cli/commit/982ae298aacb8bf229265f8264507dfcc1dffc14) | docs(mac-capture): link copy task text reference | [bob-cli-vy.2](bob-cli-vy.2.md) | 2026-12-08 13:27:35 EST |
| bob-mac-capture | [`bob-mac-capture@06f4d01`](https://github.com/bobs-org/bob-mac-capture/commit/06f4d0174757e1f0c014313a9e5f0afc7ad43558) | feat(capture): add copy task text submit action | [bob-cli-vy.2](bob-cli-vy.2.md) | 2026-12-08 13:28:10 EST |
| bob-mac-capture | [`bob-mac-capture@6dcdd97`](https://github.com/bobs-org/bob-mac-capture/commit/6dcdd9728b8cac9392b95456657c12eee1fd0d97) | fix(capture): correct copy-text test argument order | [bob-cli-vy.2](bob-cli-vy.2.md) | 2026-12-08 13:43:51 EST |
| bob-mac-capture | [`bob-mac-capture@bbe281f`](https://github.com/bobs-org/bob-mac-capture/commit/bbe281f624b923b58ae7940dde6ce258b0eab199) | fix(mac-capture): make copy text sequence test discoverable | [bob-cli-vy.2](bob-cli-vy.2.md) | 2026-12-08 14:05:54 EST |
| bob-mac-capture | [`bob-mac-capture@0052e88`](https://github.com/bobs-org/bob-mac-capture/commit/0052e88aeafef13c91a82123aa1b84bb5a1650ca) | test(mac-capture): fix async helper in test closure | [bob-cli-vy.2](bob-cli-vy.2.md) | 2026-12-08 15:09:25 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vy.2--2][1] | Review parent epic constraints before closing the Mac Capture phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vy.2.md

<!-- sase:referenced-by:end -->
