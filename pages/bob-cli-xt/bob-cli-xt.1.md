# Bead: bob-cli-xt.1 — Print prose notes as prose, footnotes included

[Bead Pages](../README.md) / [bob-cli-xt](README.md) / bob-cli-xt.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6m.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6m.plan.md) · **Assignee:** `bob-cli-xt.1` · **Size:** medium
**Created:** 2026-12-13 20:24:13 EST · **Closed:** 2026-12-13 22:30:46 EST
**Plan:** [202612/prose\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_snapshots.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:638e5d3aeafa4dc8aa743f45 | attached via sase artifact create --bead |
| related | file:explicit:c2043d902920995191ad2725 | attached via sase artifact create --bead |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

print_profile: Give prose notes their own PDF treatment in the note snapshot renderer (PROSE kicker, summary as the dek, no synthetic Content heading) and print Markdown footnotes as real footnotes, closing note 17 on bob-cli-87.

## Notes

[2026-12-14T02:39:51Z · bob-cli-xt.1] print_profile done: NoteKind::Prose ([[prose]]/[[article]]), PROSE kicker + summary dek, Content heading peeled to preamble, real Markdown footnotes (named/repeat/missing/inline/code). Existing goldens byte-identical except new footnote syntax. sase_blog_contents rendered -o outside vault from scratch copy: PROSE masthead, dek, superscripts + page footnotes; artifacts file:explicit:c2043d902920995191ad2725 (p1) and file:explicit:638e5d3aeafa4dc8aa743f45 (p3). bob-cli-87 note 17 recorded. just docs-gen/docs-check passed; just lint passed. epic-symbols: none. Live vault untouched. just check staged as prepared host completion.

[2026-12-14T03:30:46Z · bob-cli-xt.1--1] Closed by explicit `sase stitch create -B close` after create_commit landed 8c4c8e0b ("feat(highlights): print prose notes with PROSE masthead and real footnotes"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-xt.1` if more work remains.

## Dependencies

- **Blocks:** [bob-cli-xt.11](bob-cli-xt.11.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xt.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xt.1.md) | [bob-cli-xt.1](bob-cli-xt.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`8c4c8e0`](https://github.com/bobs-org/bob-cli/commit/8c4c8e0b41b652d90aa5927c6800006b052f4c53) | feat(highlights): print prose notes with PROSE masthead and real footnotes | [bob-cli-xt.1](bob-cli-xt.1.md) | 2026-12-13 22:30:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xt.1--1][1] | Need the phase scope, notes, and current status after verification | 1 |
| read-by | [agent:ir--code][2] | Check child notes for the same bob-plugins test failures | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xt.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ir.md

<!-- sase:referenced-by:end -->
