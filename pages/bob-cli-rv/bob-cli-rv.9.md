# Bead: bob-cli-rv.9 — Decision record and Rotten Log glossary follow the stamped grammar

[Bead Pages](../README.md) / [bob-cli-rv](README.md) / bob-cli-rv.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ho](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ho.md) · **Assignee:** `bob-cli-rv.9` · **Size:** small
**Created:** 2026-11-28 08:22:27 EST · **Closed:** 2026-11-28 12:25:35 EST
**Plan:** [202611/task\_log\_datetime\_stamps.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/task_log_datetime_stamps.md)

## Description

memory: apply the accepted memory decisions (the new decision record with its supersession marks, and the Rotten Log glossary grammar), then regenerate AGENTS.md and the generated docs.

## Notes

[2026-11-28T17:25:25Z · bob-cli-rv.9] PROPOSED FOLLOW-UP: just docs-check lint fails on pre-existing docs/reference/vault-format.md word budget (6011+ words vs 6000 cap; file untouched by this epic, same failure noted on bob-cli-rv.7 and tracked under bob-cli-oc)

[2026-11-28T17:25:35Z · bob-cli-rv.9] Memory phase done: added decisions:task-log-entries-are-stamped-at-write (accepted, 2026-11-28, inside layout + write-instant Reopen), marked it in superseded_by of rotten-keeps-are-logged and next-keeps-ask-an-optional-rotten-reason with retirement back-links, updated glossary:rotten-log to the stamped grammar, ran sase memory init + just docs-gen (docs-gen clean; AGENTS.md/CLAUDE.md/README/decisions roster/decisions.md/glossary.md regenerated). just docs-check fails only on the pre-existing untouched vault-format.md word-budget overage (recorded as PROPOSED FOLLOW-UP, tracked under bob-cli-oc). No epic-symbol entries remain.

## Dependencies

- **Depends on:** [bob-cli-rv.7](bob-cli-rv.7.md) ✓ · ⧖ 2026-11-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-rv.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-rv.9/README.md) | [bob-cli-rv.9](bob-cli-rv.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b307eb4`](https://github.com/bobs-org/bob-cli/commit/b307eb41d8ab7f11044c04c5705a6eda3986f83e) | docs(memory): stamped task-log decision record and rotten-log glossary | [bob-cli-rv.9](bob-cli-rv.9.md) | 2026-11-28 12:26:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-rv.9][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-rv.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-t2.4--1][3] | Check whether the vault-format budget issue is resolved or still an existing follow-up | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-rv.9/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-rv.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.4.md

<!-- sase:referenced-by:end -->
