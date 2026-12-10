# Bead: bob-cli-wc.4 — +stem record refs in capture grammar (bob-cli, additive)

[Bead Pages](../README.md) / [bob-cli-wc](README.md) / bob-cli-wc.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6d.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6d.plan.md) · **Assignee:** `bob-cli-wc.4` · **Size:** medium
**Created:** 2026-12-09 12:07:36 EST · **Closed:** 2026-12-09 13:12:40 EST
**Plan:** [202612/record\_ref\_plus\_and\_sections.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_ref_plus_and_sections.md)

## Description

record-ref-grammar: lex `+stem` in record note text, resolve it exact-or-refuse against one album snapshot, write `[[album/stem|Title]]`, report `record_ref` spans and `record.links` JSON, and bump the grammar revision with no `!`.

## Notes

[2026-12-09T18:12:40Z · bob-cli-wc.4] Grammar 44 +stem record refs: lex/resolve/expand against one album snapshot, record_ref spans + record.links / record_note.links JSON, Keep-as-text rewrites. Verified just check, just docs-check, CLI expansion/refusal/literal/stale/case-fold/digit-leading/mixed-bulk tests, file-open + N-vs-4N guards. Bench debug p50 parse-task 16.6ms parse-record 21.8ms dry-task 22.5ms dry-record 28.1ms. No epic-symbol leftovers.

## Dependencies

- **Blocks:** [bob-cli-wc.5](bob-cli-wc.5.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wc.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.4/README.md) | [bob-cli-wc.4](bob-cli-wc.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`8be8c4b`](https://github.com/bobs-org/bob-cli/commit/8be8c4bdc7943154a58496e2abb31819f1921c59) | feat(capture): admit +stem record refs in record note text | [bob-cli-wc.4](bob-cli-wc.4.md) | 2026-12-09 13:13:45 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.4][1] | Need the phase scope, design file, and remaining notes before finishing | 3 |
| read-by | [agent:bob-cli-wc.8.5.land--2][2] | Reread descendant notes for full nested closeout review | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.land.md

<!-- sase:referenced-by:end -->
