# Bead: bob-cli-w1.5 — Carry the hidden-note count into the reference note

[Bead Pages](../README.md) / [bob-cli-w1](README.md) / bob-cli-w1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8n.plan` · **Assignee:** `bob-cli-w1.5` · **Size:** small
**Created:** 2026-12-08 14:29:06 EST · **Closed:** 2026-12-08 18:56:47 EST
**Plan:** [202612/hide\_tag\_note\_bullets.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/hide_tag_note_bullets.md)

## Description

ref-note-count: stamp a hidden_notes marker extra when hiding removed notes, register it as a standard field so scans project it into reference-note frontmatter, and drop it on an overwrite with --show-hidden.

## Notes

[2026-12-08T23:24:23Z · bob-cli-w1.5] Verified: hidden_notes is a standard marker extra after return_links; vault-note create stamps it only when hiding applied and N>0; -U and -o paths covered; bob ref scan projects it and a rescan keeps it; overwrite retain_note_local_frontmatter drops a stale hidden_notes. Unit tests plus CLI scan and album -o stamp tests passed. Epic-symbols clean. Glossary note-bullet is deferred to track-hiding per the epic plan.

[2026-12-08T23:51:08Z · bob-cli-w1.5--1] PROPOSED FOLLOW-UP: just check is red on the clean base tree from two capture_language tests (hide_is_accepted_only_as_a_whole_tag_on_record_note_lines, record_hide_note_tags_are_not_task_type_spans_or_completions) — same panics as bob-cli-w1 DISCOVERED ISSUE; not caused by hidden_notes; no task bead tracks it yet

[2026-12-08T23:56:47Z · bob-cli-w1.5--1] Verified: hidden_notes is a standard marker extra after return_links; vault-note create stamps it only when hiding applied and N>0; -U and -o paths covered; bob ref scan projects it and a rescan keeps it; overwrite retain_note_local_frontmatter drops a stale hidden_notes. Unit tests plus CLI scan and album -o stamp tests passed. Epic-symbols clean. just check is red on the clean base tree from two capture_language tests already recorded on bob-cli-w1; this phase does not keep those open.

## Dependencies

- **Depends on:** [bob-cli-w1.4](bob-cli-w1.4.md) ✓ · ⧖ 2026-12-08

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w1.5.md) | [bob-cli-w1.5](bob-cli-w1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`54c74a6`](https://github.com/bobs-org/bob-cli/commit/54c74a6ef843338e42820a805c053256d03f9169) | feat(hide): stamp hidden\_notes on vault-note markers | [bob-cli-w1.5](bob-cli-w1.5.md) | 2026-12-08 18:58:28 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w1.5--1][1] | Need phase scope, notes, and whether earlier work landed | 1 |
| read-by | [agent:bob-cli-w1.6][2] | check ref-note-count status for ordering | 1 |
| read-by | [agent:bob-cli-w1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-w1.5.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-w1.6/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-w1.land/README.md

<!-- sase:referenced-by:end -->
