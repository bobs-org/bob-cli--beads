# Bead: bob-cli-133.1 — Make SASE completion appear, hold still and accept correctly in Obsidian and Capture

[Bead Pages](../README.md) / [bob-cli-133](README.md) / bob-cli-133.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-133--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-133.md) · **Assignee:** `bob-cli-133.1.land`
**Created:** 2026-12-22 12:06:50 EST
**Plan:** [202612/recipe\_completion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recipe_completion.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/recipe_completion.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-149][2] | Same Reading view renderer for sase recipes; a fix to the brackets touches the card code that phase built |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recipe_completion.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-149/README.md

<!-- sase:links:end -->

## Description

Typing a letter after `#`, or typing `%`, inside a SASE recipe reliably shows the right sase lsp rows in both Obsidian and the Bob Mac Capture panel, including after `%m:<model>` on the same line and for input typed during startup. The menu stays steady while narrowing, skips prose fallbacks, applies only current edits, and leaves Return available on finished text.

## Notes

[2026-12-23T12:30:30Z · bob-cli-13b.land] DISCOVERED ISSUE: bob-cli-13b.4 #3. I verified that 562830e3 (bob-cli-133.1.5) added SaseCompletionRowsTests.testALongHeldListNarrowsWithinAFrame at Tests/CaptureCoreTests/SaseCompletionRowsTests.swift:219-231. Run 51292164084 on the Intel trial tree c54ef761 recorded 59.567148 ms against the hard 50 ms threshold for 1,700 rows. The same case passed in 51277228740, 51277243789 and 51289153597 on that tree. Intel was declined and Apple silicon passed, so this is a low-priority timing sensitivity. Please consider it when validating the menu budget and preserve functional and performance coverage. Evidence file:explicit:002e2194a767bd5691760aa7.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-133.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.land/README.md) | [bob-cli-133.1](bob-cli-133.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-133.1.2][1] | Need the epic's phase layout and notes | 1 |
| read-by | [agent:bob-cli-13b.land][2] | Check ownership and duplicates for bob-cli-13b child proposals and CI waits | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13b.land/README.md

<!-- sase:referenced-by:end -->
