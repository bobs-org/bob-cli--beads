# Bead: bob-cli-13m.1 — Capture clip modifiers: \`%c!\` files the clip, \`%c\*\` expands it now

[Bead Pages](../README.md) / [bob-cli-13m](README.md) / bob-cli-13m.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13m--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13m.md) · **Assignee:** `bob-cli-13m.1.land`
**Created:** 2026-12-22 14:48:43 EST
**Plan:** [202612/capture\_clip\_modifiers.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_modifiers.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_clip_modifiers.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_modifiers.md

<!-- sase:links:end -->

## Description

In a capture draft, `%c!` saves clipboard text as a linked file. Typing `%c*` puts the clip in the draft at once, so copying again leaves earlier items intact.

## Notes

[2026-12-23T12:40:19Z · bob-cli-13b.land] DISCOVERED ISSUE, repaired in the bob-cli-13b landing edits. The 8e0b92f7 clip additions immediately after 20db131b brought docs/keyboard.md to 6,001 words and docs/protocol.md to 6,002 on merged master. I tightened the Peek and Go To wording and verified the combined docs-check passes all gates on these files. Keep both feature changes. No separate fix requested.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13m.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.land/README.md) | [bob-cli-13m.1](bob-cli-13m.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13b.land][1] | Verify whether combined 8e0b92f7 and 20db131b page budget failures have an owner | 1 |
| read-by | [agent:bob-cli-13m.1.1][2] | epic context | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13b.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.1/README.md

<!-- sase:referenced-by:end -->
