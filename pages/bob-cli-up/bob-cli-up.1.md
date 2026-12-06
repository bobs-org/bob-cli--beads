# Bead: bob-cli-up.1 — Record editions print again: emit the record's own destination

[Bead Pages](../README.md) / [bob-cli-up](README.md) / bob-cli-up.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.hu](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.hu.md) · **Assignee:** `bob-cli-up.1` · **Size:** small
**Created:** 2026-12-05 18:29:40 EST · **Closed:** 2026-12-05 18:45:47 EST
**Plan:** [202612/printed\_outlines.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/printed_outlines.md)

## Description

record_anchor: every `bob ref create <album>/<record>` refuses today with `album edition lost 1 records (rec-…)`, because a record edition never prints its `rec-*` anchor while the coverage check expects it. Emit the anchor, keep the fail-closed check, and add the real-pandoc test that would have caught it.

## Notes

[2026-12-05T23:45:47Z · bob-cli-up.1] Added the record edition's own anchor before its first field; updated the projection golden and asserted the PDF named destination plus a real record CLI create. Projection test and diff check pass. Render and CLI create tests are correctly gated but skipped here because footnotehyper.sty is unavailable. Strict album coverage check is unchanged; epic-symbol check reports no leftovers.

## Dependencies

- **Blocks:** [bob-cli-up.2](bob-cli-up.2.md) ✓ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-up.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-up.1/README.md) | [bob-cli-up.1](bob-cli-up.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`bb73311`](https://github.com/bobs-org/bob-cli/commit/bb73311435744b653628355b48f88dbc71aebf6a) | fix(ref): emit record edition destination anchors | [bob-cli-up.1](bob-cli-up.1.md) | 2026-12-05 18:46:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-up.1][1] | Need the phase scope and design file, including prior notes | 1 |
| read-by | [agent:bob-cli-up.3][2] | verify what phase 1 proved about record edition renders | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-up.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-up.3/README.md

<!-- sase:referenced-by:end -->
