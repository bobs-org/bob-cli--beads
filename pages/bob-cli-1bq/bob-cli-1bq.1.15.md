# Bead: bob-cli-1bq.1.15 — Glossary strand

[Bead Pages](../README.md) / [bob-cli-1bq.1](bob-cli-1bq.1.md) / bob-cli-1bq.1.15

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.plan.md) · **Assignee:** `bob-cli-1bq.1.15` · **Size:** small
**Created:** 2026-12-31 13:25:50 EST · **Closed:** 2027-01-02 00:38:55 EST
**Plan:** [202612/idea\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/idea_notes.md)

## Description

memory: add the idea-note glossary strand and the related memory notes, each only if its own memory decision was accepted.

## Notes

[2027-01-02T04:04:35Z · bob-cli-1bq.1.15] Added glossary:idea-note and decisions:idea-notes-share-one-home, updated glossary:area-note, glossary:area-card, and glossary:project-card (only the five notes authorized by idea_note_strand=yes and related_memory=yes), and regenerated AGENTS.md, CLAUDE.md, sase/memory/*, docs/reference/glossary.md, and docs/develop/decisions.md via sase memory init and bob-docs gen. Verified: sase memory read on all five strands, sase memory list, sase instructions render, cargo fmt --all -- --check, sase bead epic-symbols (none), and BOB_BIN=$(which bob) just docs-check (all gates green: lint, generated drift, strict Zensical build, published URLs, offline lychee 136121 links/0 errors, edit links, search smoke, tutorial, CLI media, 449 passed/1 skipped unit tests). Zero Rust or bob-plugins files modified; handing just check to prepared monitor completion.

[2027-01-02T05:38:43Z · bob-cli-1bq.1.15--1] PROPOSED FOLLOW-UP: corroborate bob-cli-12o (bug) — prepared host completion for just check exited 0 (monitor bhbt7zyqs4zm, tool run 4694dce4834b6cb6f1a64509afba49d2, verdict pass, KNOWN 0, FLAKY 0) but host completion refused auto-landing with missing_required_stage:{formatting,ruff,mypy,validation,scoped_tests} and launched a recovery turn.

[2027-01-02T05:38:55Z · bob-cli-1bq.1.15--1] Completed memory updates for bob-cli-1bq.1.15 under accepted decisions (idea_note_strand=yes, related_memory=yes): added glossary:idea-note and decisions:idea-notes-share-one-home, updated glossary:area-note, glossary:area-card, and glossary:project-card, and regenerated AGENTS.md, CLAUDE.md, sase/memory/*, docs/reference/glossary.md, and docs/develop/decisions.md. Verified on the exact unchanged tree (HEAD 2848d9f11, all 12 dirty-file SHA-256 digests match tool run fingerprint_after): just check passed (monitor bhbt7zyqs4zm, tool run 4694dce4834b6cb6f1a64509afba49d2, exit 0, verdict pass, KNOWN 0, FLAKY 0); BOB_BIN=$(which bob) just docs-check passed all gates; sase bead epic-symbols bob-cli-1bq.1.15 reported none.

## Dependencies

- **Depends on:** [bob-cli-1bq.1.14](bob-cli-1bq.1.14.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1bq.1.15](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.1.15.md) | [bob-cli-1bq.1.15](bob-cli-1bq.1.15.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2233beb`](https://github.com/bobs-org/bob-cli/commit/2233beb8a353df2fa3fadd6033a10afb4b5afddc) | docs(memory): add idea-note glossary strand and one-home decision record | [bob-cli-1bq.1.15](bob-cli-1bq.1.15.md) | 2027-01-02 00:40:33 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1bq.1.15--1][1] | Check bead state and notes after monitor completed | 1 |
| read-by | [agent:bob-cli-1bq.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.1.15.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.1.land.md

<!-- sase:referenced-by:end -->
