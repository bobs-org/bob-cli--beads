# Bead: bob-cli-wc.5 — record\_ref completion, the record\_ref comma alias, and the wrong-menu fixes

[Bead Pages](../README.md) / [bob-cli-wc](README.md) / bob-cli-wc.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6d.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6d.plan.md) · **Assignee:** `bob-cli-wc.5` · **Size:** medium
**Created:** 2026-12-09 12:07:36 EST · **Closed:** 2026-12-09 15:07:08 EST
**Plan:** [202612/record\_ref\_plus\_and\_sections.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_ref_plus_and_sections.md)

## Description

record-ref-completion: claim `record_ref` for `+` on record note text before task_parent, give `,` its own `record_ref` alias id, and stop the task-type, `/`, and `=` relation menus from opening on record note text.

## Notes

[2026-12-09T20:06:58Z · bob-cli-wc.5] PROPOSED FOLLOW-UP: just lint/clippy -D unused fails on clean base (src/native/books/request.rs authored/Other, sources/authored.rs parse_authored/parse_line/etc. dead_code); blocks just check for any bead — needs a dedicated cleanup bead

[2026-12-09T20:07:08Z · bob-cli-wc.5] record_ref completion live: + claims record_ref before task_parent (bare + initial_selection none, no picker/auto_apply, current excluded), mid-line # offers only #hide via record_tag, - # keeps drawer, route errors stay album diagnostics, , aliases to + with RecordRef id on record note (glued/@album literal), = and mid-line / stay literal. Grammar 45. Bench (debug, BOB_DIR=~/bob): record_ref eat p50 38ms/106 rows/36KB, zettel p50 37ms/73 rows/18KB (budgets met); task drafts open zero album files; N-vs-4N completion scales linearly with bounded payload. Tests: lib capture_complete/records (55), alias_tip (13), rewrite record guards, cli complete_records (24) incl. compat task_parent->record_ref. Docs updated (capture.md, compatibility, cli refs, json-outputs) + capture-alias memory + init. just docs-check passes; just lint blocked by pre-existing books dead_code on clean tree (noted as follow-up).

## Dependencies

- **Depends on:** [bob-cli-wc.4](bob-cli-wc.4.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-wc.6](bob-cli-wc.6.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-wc.7](bob-cli-wc.7.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wc.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.5/README.md) | [bob-cli-wc.5](bob-cli-wc.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`21d00ce`](https://github.com/bobs-org/bob-cli/commit/21d00ce37be8bbcabb8579f1cd4df144a26d7660) | feat(capture): claim record\_ref for + on record note text | [bob-cli-wc.5](bob-cli-wc.5.md) | 2026-12-09 15:08:25 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.5][1] | notes | 2 |
| read-by | [agent:bob-cli-wc.8.5.land--2][2] | Reread descendant notes for full nested closeout review | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.land.md

<!-- sase:referenced-by:end -->
