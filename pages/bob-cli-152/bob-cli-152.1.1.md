# Bead: bob-cli-152.1.1 — A \`\>\` line is always a transfer

[Bead Pages](../README.md) / [bob-cli-152.1](bob-cli-152.1.md) / bob-cli-152.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-152.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-152.plan.md) · **Assignee:** `bob-cli-152.1.1` · **Size:** small
**Created:** 2026-12-23 14:47:55 EST · **Closed:** 2026-12-23 22:53:39 EST
**Plan:** [202612/transfer\_tasks\_into\_notes\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/transfer_tasks_into_notes_1.md)

## Description

guard: bob-cli fix(capture)! so a `>` line claims its item before notebooks and records do, with teaching refusals for destinations not built yet, grammar 59, and new `>` bench lanes. Lands and ships on its own.

## Notes

[2026-12-24T02:06:57Z · bob-cli-152.1.1] PROPOSED FOLLOW-UP: Editor accepts an escaped transfer bullet that capture refuses — for "@work\n- @dev+noodle \> look", bob capture refuses with list_bullet_marker while capture-parse reports an ordinary task with no diagnostic. The same on 07f813051, before this phase. Notebook and record lists now agree; only lists under an area or project header differ.

[2026-12-24T02:07:07Z · bob-cli-152.1.1] PROPOSED FOLLOW-UP: The \> escape cannot be typed in an editor that runs capture-rewrite — typing "\" after a task source ("@dev+noodle \") is rewritten to "%", so the backslash is gone before the ">" arrives. Pasted text and the command line work. Same on 07f813051, before this phase.

[2026-12-24T03:53:39Z · bob-cli-152.1.1] A `>` line now claims its item before notebooks and records in both parsers. Record, album, notebook, and prose destinations are refused with their own codes (transfer_destination_record/_album/_notebook/_prose), and a missing source is reported first (task_not_found or move_missing_note). `\>` keeps the line as text and drops its backslash in record notes and notebook lists too.

Verified: `sase tool run check` passed on c39bf74bb plus this change (run fcc1ae37cc8aa17f6c94a244bbf345ab). After moving onto ada0801c9, the lib capture tests (3040), CLI capture tests (2871), docs_reference golden, and docs-check passed; the full check was not repeated there. New tests prove both parsers agree for single items, bulk drafts, and items with child bullets, and that a missing record, a missing source, and trailing text write nothing, live and dry run.

Differences from the plan: the grammar is 61, because 59 and 60 were taken upstream. None of the plan's final refusal messages are used yet, because they point to destinations `>` still refuses; every refusal names plain capture instead. A bullet like `- @a+x > @b` under a notebook header is now refused with list_bullet_marker, as under an area header.

Bench on a vault copy, change against 07f813051: no regression; numbers are in the commit body. For bob-cli-152.1.5: docs/reference/capture-syntax.md is at its 6000-word budget, so a new line there needs a cut. Follow-ups are in the notes.

## Dependencies

- **Blocks:** [bob-cli-152.1.5](bob-cli-152.1.5.md) ◐ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-152.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.1/README.md) | [bob-cli-152.1.1](bob-cli-152.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`12bc8bb`](https://github.com/bobs-org/bob-cli/commit/12bc8bb5aaa78bb0f9b14b64c8bed1b8c7717810) | fix(capture)!: treat every \`\>\` line as a transfer | [bob-cli-152.1.1](bob-cli-152.1.1.md) | 2026-12-23 22:55:07 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-152.1.1][1] | Confirm the close | 3 |
| read-by | [agent:bob-cli-152.1.2][2] | Check whether the parallel guard phase has landed | 1 |
| read-by | [agent:bob-cli-152.1.3][3] | Whether the guard phase landed and what it changes for prose sections after > | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.3/README.md

<!-- sase:referenced-by:end -->
