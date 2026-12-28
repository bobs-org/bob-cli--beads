# Bead: bob-cli-19m — Add glossary terms for Task Template and Task Chip

[Bead Pages](../README.md) / bob-cli-19m

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-18s.1.land--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-18s.1.land.md) · **Size:** xsmall
**Created:** 2026-12-28 12:52:28 EST · **Closed:** 2026-12-28 18:07:03 EST

## Description

The glossary has no entry for "task template" or "task chip", though both shipped with epic bob-cli-18s.1. Bryan asked for them in requirement 4 of bob-cli-18s, which arrived after that epic was approved.

The landing plan `plan:202612/land_task_templates.md` proposed both, with the exact texts. Its two decisions (`task_template_term` and `task_chip_term`) were settled automatically as "no", because no human reviewed that plan. So nobody has turned the terms down. They need Bryan's permission for the memory edit.

---

\## Memory update

- **Path:** `glossary/task-template.md`

Add two strands to the glossary web: `task-template` and `task-chip`. Requirement 4 of `bob-cli-18s` asks for both. Then run `sase memory init` and `just docs-gen`.

Add the strand `glossary:task-template`:

\```markdown
---
keyword: Task Template
aliases:
  - named template
---

A named [[capture]] draft under `task_templates` in Bob's config. It stands for tasks
you create again and again, such as a week review and the day summary it starts after.
Date names such as `{yesterday}` and `{last-week.sunday}` are filled in when the
template is used.

A block ID with a date in it means "once". `^day-{yesterday}` exists once per day, so
using the template again adds only what is missing. A task without a block ID is new
every time. The tasks can carry `#agent`, a [[sase-block]] and [[task-relation]]s like
any captured task.

Use one with `bob templates add <id>`, Ctrl+T in Obsidian, the Control-T shelf of the
[[capture-panel]], or a [[task-chip]]. `bob templates check` finds mistakes.

Not a `%t` template, which fills one shape from rows you type and is listed under Recent
templates on each machine. Not a Copy card template (`copy.templates`) and not a
[[recipe]]. See `docs/task-templates.md`.
\```

Add the strand `glossary:task-chip`:

\```markdown
---
keyword: Task Chip
aliases:
  - add chip
---

An inline code span in an Obsidian note that starts with `add:` (or `add[LABEL]:`) and
names one [[task-template]], such as `add: week-review`. It never holds task text
([[decisions:task-chips-name-a-template]]).

The `bob-chips` plugin draws it as a pink ＋ capsule with the number of tasks that are
missing. `⌘↵` or a click adds them. When every task exists the chip shows ✓, and the
same press opens the last one. ✓ means the tasks exist, not that their work is done.
Using a chip never completes the task it sits on.

Tasks go to the note the template names, or else to the chip's own note. `⌘↵` counts
task chips and [[command-chip]]s together. Shift+Click previews the template, and
`Mod+Shift+Y` makes or edits a chip. On mobile and in `mail/`, `ref/`, `ref_history/`,
`.bob/` and `_conflicts/` notes it adds nothing.

Not a [[copy-chip]], and not a [[task-link]], which points at one task that exists. See
[Bob Chips](https://bobs-org.github.io/reference/plugins/bob-chips/).
\```

Check each sentence against `docs/task-templates.md` and bob-plugins `docs/bob-chips.md` before publishing. Edit no other note.

## References

- [plan:202612/land\_task\_templates.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/land_task_templates.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-19m: Add glossary terms for Task Template and Task Chip [closed]"]
```

## Runs

- [bob-cli-19q](../bob-cli-19q/README.md) ✓ done · 2026-12-28

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-18s.1.land--2][1] | Confirm the glossary follow-up is still open before citing it | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-18s.1.land.md

<!-- sase:referenced-by:end -->
