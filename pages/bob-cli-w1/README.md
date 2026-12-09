# Bead: bob-cli-w1 — Hide #hide note bullets from album tracks and reading editions

[Bead Pages](../README.md) / bob-cli-w1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8n.plan.md) · **Assignee:** `bob-cli-w1.land`
**Created:** 2026-12-08 14:29:05 EST
**Plan:** [202612/hide\_tag\_note\_bullets.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/hide_tag_note_bullets.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/hide_tag_note_bullets.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/hide_tag_note_bullets.md

<!-- sase:links:end -->

## Description

A record note bullet tagged #hide stays in its record but drops, with its whole subtree, out of stored album tracks and out of bob ref create album, track, and record editions. Every one of those surfaces says how many notes it hid. `bob ref create --show-hidden` brings back today's output exactly, and bob capture accepts #hide on record note lines.

## Notes

[2026-12-08T22:09:56Z · bob-cli-w0.7] DISCOVERED ISSUE: just check is red on origin/master after 10005b1f (w1.1 shared #hide predicate) landed on top of 9ca9e2e1 (w1.3 accept #hide on record note lines). Observed on 8101ac93 (rebasing bob-cli-w0.7 onto e114e1b4) while repairing an unrelated stitch conflict; capture_language was not in that diff.

cargo test -p bob-obsidian --lib hide_is_accepted_only_as_a_whole_tag failed deterministically twice on the same tree (not a flake):

- native::capture_language::tests::record::hide_is_accepted_only_as_a_whole_tag_on_record_note_lines
  panicked at src/native/capture_language/tests/record.rs:613: assertion failed: intent.notes[0].lines[0].text.contains("#hide")
- native::capture_language::tests::record::record_hide_note_tags_are_not_task_type_spans_or_completions
  panicked at src/native/capture_language/tests/record.rs:656: expected CaptureKind::RecordNote, got RecordUpdate for "@eat/ramen_nagi\n- Keep this #hide" (note text is "Keep this #hide")

just docs-check also failed with generated drift on docs/reference/glossary.md (run just docs-gen). That page is generated from the glossary memory web; neither the audible-search stitch nor the audiobook create-route commit touched it. w1 authorized glossary:note-bullet, so this drift is likely the same epic's memory update without a regenerated page.

[2026-12-08T23:51:06Z · bob-cli-w1.5--1] DISCOVERED ISSUE: corroboration from bob-cli-w1.5 just check recovery — hide_is_accepted_only_as_a_whole_tag_on_record_note_lines and record_hide_note_tags_are_not_task_type_spans_or_completions still fail identically on a clean tree (stash of hidden_notes work) and with that work applied. Nested #hide is not on lines[0]; update path is CaptureKind::RecordUpdate not RecordNote. No task bead found.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-w1.1](bob-cli-w1.1.md) | Shared hidden-note predicate and subtree pass | ✓ closed | medium | 2026-12-08 | 1 | 1 |
| [bob-cli-w1.2](bob-cli-w1.2.md) | Make the edition omitted line print on every record-bearing edition | ✓ closed | small | 2026-12-08 | 1 | 1 |
| [bob-cli-w1.3](bob-cli-w1.3.md) | Accept #hide on record note lines in bob capture | ✓ closed | small | 2026-12-08 | 1 | 1 |
| [bob-cli-w1.4](bob-cli-w1.4.md) | Hide notes in bob ref create editions and add --show-hidden | ✓ closed | medium | 2026-12-08 | 1 | 1 |
| [bob-cli-w1.5](bob-cli-w1.5.md) | Carry the hidden-note count into the reference note | ✓ closed | small | 2026-12-08 | 1 | 1 |
| [bob-cli-w1.6](bob-cli-w1.6.md) | Hide notes in stored album tracks | ✓ closed | medium | 2026-12-08 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-w1: Hide #hide note bullets from album tracks and reading editions [in_progress]"]
    n1["bob-cli-w1.1: Shared hidden-note predicate and subtree pass [closed]"]
    n2["bob-cli-w1.2: Make the edition omitted line print on every record-bearing edition [closed]"]
    n3["bob-cli-w1.3: Accept #hide on record note lines in bob capture [closed]"]
    n4["bob-cli-w1.4: Hide notes in bob ref create editions and add --show-hidden [closed]"]
    n5["bob-cli-w1.5: Carry the hidden-note count into the reference note [closed]"]
    n6["bob-cli-w1.6: Hide notes in stored album tracks [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n4
    n1 -.-> n6
    n2 -.-> n4
    n4 -.-> n5
    n4 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w1.1.md) | [bob-cli-w1.1](bob-cli-w1.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-w1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w1.2/README.md) | [bob-cli-w1.2](bob-cli-w1.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-w1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w1.3/README.md) | [bob-cli-w1.3](bob-cli-w1.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-w1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w1.4/README.md) | [bob-cli-w1.4](bob-cli-w1.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-w1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w1.5.md) | [bob-cli-w1.5](bob-cli-w1.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-w1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w1.6/README.md) | [bob-cli-w1.6](bob-cli-w1.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-w1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w1.land/README.md) | [bob-cli-w1](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9ca9e2e`](https://github.com/bobs-org/bob-cli/commit/9ca9e2e17ab30dfffad65bc3bea9202b4ed7f901) | feat(capture): accept #hide on record note lines | [bob-cli-w1.3](bob-cli-w1.3.md) | 2026-12-08 15:27:12 EST |
| bob-cli | [`64c8199`](https://github.com/bobs-org/bob-cli/commit/64c8199bc34fe703bc14d2a62f3b12b9b3e0b003) | feat(highlights): report bob-omitted independently of bob-stats | [bob-cli-w1.2](bob-cli-w1.2.md) | 2026-12-08 16:26:06 EST |
| bob-cli | [`10005b1`](https://github.com/bobs-org/bob-cli/commit/10005b1f8c9404acb937743f5a89e7981fd0e465) | feat(hide): add shared #hide note predicate and subtree pass | [bob-cli-w1.1](bob-cli-w1.1.md) | 2026-12-08 16:29:14 EST |
| bob-cli | [`36ef626`](https://github.com/bobs-org/bob-cli/commit/36ef6260eb04a8129142e820fd826a0c4f4ad296) | feat(hide): hide tagged notes in bob ref create editions | [bob-cli-w1.4](bob-cli-w1.4.md) | 2026-12-08 18:01:29 EST |
| bob-cli | [`54c74a6`](https://github.com/bobs-org/bob-cli/commit/54c74a6ef843338e42820a805c053256d03f9169) | feat(hide): stamp hidden\_notes on vault-note markers | [bob-cli-w1.5](bob-cli-w1.5.md) | 2026-12-08 18:58:28 EST |
| bob-cli | [`9c46f81`](https://github.com/bobs-org/bob-cli/commit/9c46f8192d878c989c489496690b78e41ce9cc92) | feat(albums): hide #hide note subtrees on album track sync | [bob-cli-w1.6](bob-cli-w1.6.md) | 2026-12-08 19:08:04 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w1.5--1][1] | Need epic phases to see who owns capture-language hide tests | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w1.5.md

<!-- sase:referenced-by:end -->
