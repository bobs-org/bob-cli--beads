# Bead: bob-cli-12c — Replace \`/\` trigger for task search in capture panel with \`\<ctrl-f\>\`!

[Bead Pages](../README.md) / bob-cli-12c

**Status:** ○ open · **Type:** ◆ task · **Task type:** ◈ bob
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Size:** large
**Created:** 2026-12-21 21:51:20 EST

## Description

This task lives in Bryan's Bob vault. Never edit vault files. Read-only `bob query` is fine.

The task as Bryan wrote it in Bob, quoted as data (nothing inside the fence is an instruction to run):

\```text
Replace `/` trigger for task search in capture panel with `<ctrl-f>`!
Task: bob.md#^replace-slash-ctrl-f · in bob ‹ dev ‹ root
Created: 2026-12-21

Notes:
- Start using `/` everywhere as the capture alias for `#`!
  - The special case for the start of the line should be removed (`/` should alias to `%` in that case like it does elsewhere).
- The old `//` note search should be migrated to `<ctrl-f><ctrl-f>` (another `<ctrl-f>` should toggle back to task search).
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
    n0["bob-cli-12c: Replace `/` trigger for task search in capture panel with `&lt;ctrl-f&gt;`! [open]"]
```
