# Bead: bob-cli-130 — vault-sync quarantines a whole note, dropping a fresh capture, over a count-line or adjacent-pickup hunk

[Bead Pages](../README.md) / bob-cli-130

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-12z](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-12z/README.md) · **Size:** large
**Created:** 2026-12-22 09:52:08 EST

## Description

Found while working `bob-cli-12z`. On two consecutive days (2026-12-21 and 2026-12-22) a
task captured on the Mac vanished from its project note seconds later. Each time
vault-sync hit a both-modified Markdown conflict it could not union, kept the remote
note, and moved the whole local note to `_conflicts/`. The new task survived only in
that copy, while the daily note kept a Task Link to a block ID that no longer existed.

Replaying each merge's three inputs through `git merge-file --diff3` gives exactly one
conflicting hunk per merge, and neither is a real disagreement:

1. **Generated count line (Dec 21).** Both sides rewrote the Tasks count summary under
   `## Tasks`: the Mac raised next/wip by one and the server raised open by one. The new
   task itself merged cleanly.
2. **Capture above an agent pickup (Dec 22).** The Mac inserted a task directly above a
   task line that the server had just rewritten from `[*]` to `[/]` with its agent link.
   Local keeps that line unchanged and only adds lines before it.

The current rule accepts a union only when a hunk's base section is empty, so both fall
back to quarantine. The loss is also quiet in the status record: `task_losses` and
`pending_task_losses` were empty after the Dec 22 merge, because the task-loss guard
compares against IDs already on `origin/master` and this ID never got there.

Worth designing: resolve the generated count line by recomputing it or taking either
side; accept a hunk where one side equals base plus a pure insertion at its edge; and
list task IDs that exist only in a new conflict copy as losses. Keep the policy's stated
reasons for whole-file quarantine in `docs/vault-git-sync.md` (Conflict policy) in view.
Read the decisions roster before changing it.

---

\## Bug

- **Location:** `src/native/vault_sync.rs::try_union_merge`

Use two clones of one scratch vault with a project note that has a `## Tasks` count
line and a `### Next & In Progress` lane holding one `[*]` task.

1. In clone A, change that task's `[*]` to `[/]`, add an agent link, and push.
2. In clone B, insert a new `[*]` task with a block ID directly above it and commit.
3. Run `bob vault-sync` in clone B. The note is quarantined and the new task is gone.

For the second trigger, have A and B each add a task in different lanes and each update
the count line. The tasks merge cleanly, but the count line quarantines the note.


Bryan silently loses newly captured tasks, including ones meant to launch an agent, and has to notice and dig them out of a conflict copy by hand.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-130: vault-sync quarantines a whole note, dropping a fresh capture, over a count-line or adjacent-pickup hunk [open]"]
```
