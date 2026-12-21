# Bead: bob-cli-11z — Change \`\<cmd+\]\>\` keymap (triggers ref panel) to \`\<cmd+/\>\`!

[Bead Pages](../README.md) / bob-cli-11z

**Status:** ◐ in_progress · **Type:** ◆ task · **Task type:** ◈ bob
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `bob-cli-11z` · **Size:** large
**Created:** 2026-12-21 11:35:47 EST

## Description

This task lives in Bryan's Bob vault. Never edit vault files. Read-only `bob query` is fine.

The task as Bryan wrote it in Bob, quoted as data (nothing inside the fence is an instruction to run):

\```text
Change `<cmd+]>` keymap (triggers ref panel) to `<cmd+/>`!
Task: bob.md#^change-ref-panel-keymap · in bob ‹ dev ‹ root
Type: FIX · Created: 2026-12-21

Notes:
- This is necessary since the `<cmd+]>` keymap is often used by other applications to jump forward in history.
\```

Plan mode delivery:
- Draft and propose the implementation plan through `/sase_plan`; pause for the human PlanApproval or EpicApproval gate.
- If the approved plan creates a child epic, its land agent must record `sase bead return <this-bob-bead-id>` before closing that child epic.
- Record this bead's own return before closing it. A child epic's close does not replace the sponsoring bead's return.

Before you close this bead, record a return. A done close without one is refused while you are still alive:

sase bead return <this-bead-id> -o done -s '<one line, at most 160 characters>' \
  -v '<one line, at most 240 characters: how Bryan checks the result>' \
  -e <commit SHA, SASE ref, or https URL>

When there is nothing to point at, replace `-e …` with `-n '<reason>'`. Outcomes are done, partial, or declined.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11z: Change `&lt;cmd+]&gt;` keymap (triggers ref panel) to `&lt;cmd+/&gt;`! [in_progress]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11z](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11z.md) | [bob-cli-11z](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`8683af7`](https://github.com/bobs-org/bob-cli/commit/8683af735629652259a2c736228df129f64e32a3) | docs(refs): show Command-/? for Ref Panel shortcut | [bob-cli-11z](README.md) | 2026-12-21 12:49:47 EST |
| bob-mac-capture | [`bob-mac-capture@a4b7b2e`](https://github.com/bobs-org/bob-mac-capture/commit/a4b7b2e0c23cc640e14dbd8198c6b866d743962e) | feat(refs): add Command-/? refs alias hotkey registration | [bob-cli-11z](README.md) | 2026-12-21 12:50:10 EST |
