# Bead: bob-cli-xq — Datetime stamps on notes added to existing tasks

[Bead Pages](../README.md) / bob-cli-xq

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1md](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1md.md) · **Assignee:** `bob-cli-xq.land`
**Created:** 2026-12-13 14:53:35 EST · **Closed:** 2026-12-13 20:40:29 EST
**Plan:** [202612/note\_bullet\_datetimes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/note_bullet_datetimes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/note_bullet_datetimes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/note_bullet_datetimes.md

<!-- sase:links:end -->

## Description

A note bullet added to a task that already exists starts with the minute it was added, as `- *YYYY-MM-DD HH:MM* — text`, whether it comes from capture or from a Bob note gesture in Obsidian. Notes written together with a new task stay plain, and a stamp never leaks into a task title, block ID, or Gmail watch.

## Notes

[2026-12-14T00:56:13Z · bob-cli-xq.land] LANDING REVIEW (bob-cli-xq.land): not closed yet; a landing tale (sase_plan_land_note_stamps) covers the remaining work and closes this epic.
Verified on bob-cli 6b4b9054 and bob-plugins f3be246d: capture stamps, agent signing, backdating, Gmail wires, same-draft creation, ^prj sections, and bob task split in throwaway vaults; note_stamp and task_split fixtures byte-identical in both repos; bob-plugins npm test green; just docs-check green; no epic-symbol entries; deployed plugins match the repo builds.
DISCOVERED ISSUES:
1. Real Obsidian: stamping a note, or pruning an abandoned o / Ctrl+Shift+O scaffold, deletes the file's final newline (openLineJoin). The prune case predates this epic but shares the helper.
2. Real Obsidian: one Undo removes the typed note together with the stamp, because the Vim adapter ignores the bob.noteStamp origin.
3. Ctrl+Shift+] on a stamped note moves the cursor to the start of the title.
4. Project promotion (bob-navigation-hotkeys) and classic book promotion (bob-cli promote_task_line) copy a requirement's stamp into the new #task title. The first was reproduced; the second was found by reading the code.
5. o/O on a project note's section bullet writes a plain note, though the contract says those are stamped.
Drift reviewed: the date-mark stamp shorthands (831df086, bob-plugins f3be246d) reuse this epic's twin and need only doc links; the log typography, records batch, build version, and album post commits need no change.
FOLLOW-UP TRIAGE: the tree-index perf flake from bob-cli-xq.3 note 1 duplicates bob-cli-vi, so it got a +1 there and no new bead. The #stamps docs-check failure from bob-cli-xq.2 note 2 was declined as obsolete: just docs-check passes every gate on 6b4b9054.

[2026-12-14T01:40:29Z · bob-cli-xq.land] LANDED by plan:202612/land_note_stamps.md.
Verified earlier by the land agent (bob-cli 6b4b9054, bob-plugins f3be246d): capture stamps, agent signing, backdating, Gmail wires, same-draft creation, ^prj sections, and bob task split in throwaway vaults; note_stamp and task_split fixtures byte-identical in both repos.
Fixed and tested in this turn:
1. Stamping or pruning an o / O / Ctrl+Shift+O scaffold keeps the file's final newline (LF, CRLF, no final newline, text after the block, ^prj notes).
2. The stamp is one isolated CodeMirror 6 transaction that touches only the note's lead, so one Undo removes only the stamp and one Redo restores it.
3. Ctrl+Shift+] on a stamped note or requirement keeps the cursor on its character; a cursor inside the stamp lands at the start of the title.
4. Project promotion (bob-navigation-hotkeys) and classic book promotion (bob-cli promote_task_line) drop the stamp from the new #task title. Subtasks, nested rows, and loose notes keep their bytes.
5. o / O on an unindented bullet under a non-structural ## section of a ^prj note opens a stamped note (stamp_project_bullets = yes).
Real Obsidian: test:e2e:task-settle-undo passes with eight new note cases (o and Ctrl+Shift+O, typed and abandoned, Esc and leaf flush); the same test fails on the previous plugin build.
Gates: bob-plugins build:check, npm test (0 failures), docs:check; bob-cli docs-gen, docs-check, just check.
Deployed to the vault: task-status-cycler 1.67.1, bob-navigation-hotkeys 2.116.1.
Integration: the date-mark stamp shorthands (831df086, bob-plugins f3be246d) reuse this epic's twin; the capture contract now links to date-marks.md#stamps.
Follow-ups: the tree-index perf flake from bob-cli-xq.3 duplicates bob-cli-vi, which has the evidence; the #stamps docs-check failure from bob-cli-xq.2 is obsolete, so no bead was filed.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-xq.1](bob-cli-xq.1.md) | Shared note-stamp grammar and stamp-free splits | ✓ closed | small | 2026-12-13 | 1 | 1 |
| [bob-cli-xq.2](bob-cli-xq.2.md) | Capture stamps notes filed under existing tasks | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xq.3](bob-cli-xq.3.md) | Obsidian readers and note gestures | ✓ closed | medium | 2026-12-13 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xq: Datetime stamps on notes added to existing tasks [closed]"]
    n1["bob-cli-xq.1: Shared note-stamp grammar and stamp-free splits [closed]"]
    n2["bob-cli-xq.2: Capture stamps notes filed under existing tasks [closed]"]
    n3["bob-cli-xq.3: Obsidian readers and note gestures [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n1 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xq.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xq.1.md) | [bob-cli-xq.1](bob-cli-xq.1.md) | 1 |
| [bbugyi200.athena.bob-cli-xq.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xq.2/README.md) | [bob-cli-xq.2](bob-cli-xq.2.md) | 1 |
| [bbugyi200.athena.bob-cli-xq.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xq.3/README.md) | [bob-cli-xq.3](bob-cli-xq.3.md) | 1 |
| [bbugyi200.athena.bob-cli-xq.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xq.land.md) | [bob-cli-xq](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2421dbf`](https://github.com/bobs-org/bob-cli/commit/2421dbf2e704ae9aaeea92a56f8a7fd752585a1d) | feat(split): drop the note stamp when a note becomes a task | [bob-cli-xq.1](bob-cli-xq.1.md) | 2026-12-13 15:45:19 EST |
| bob-plugins | [`bob-plugins@323972a`](https://github.com/bobs-org/bob-plugins/commit/323972abd912f78f5a3a992256f8f0a29a8c4565) | feat(task-notes): stamp notes added to existing tasks | [bob-cli-xq.3](bob-cli-xq.3.md) | 2026-12-13 16:21:48 EST |
| bob-cli | [`6b4b905`](https://github.com/bobs-org/bob-cli/commit/6b4b9054f77488bf0f49097a70d54920d7938e0b) | feat(capture): stamp notes added to existing tasks | [bob-cli-xq.2](bob-cli-xq.2.md) | 2026-12-13 19:33:48 EST |
| bob-cli | [`90bca34`](https://github.com/bobs-org/bob-cli/commit/90bca341e13530f034499ec1241e42b5772b19a7) | fix(books): drop the note stamp when a requirement becomes a task | [bob-cli-xq](README.md) | 2026-12-13 20:41:54 EST |
| bob-plugins | [`bob-plugins@ed43477`](https://github.com/bobs-org/bob-plugins/commit/ed434777157b18cedb9accf3fd76ced18fa6d43d) | fix(task-notes): stamp only the note and keep its undo step | [bob-cli-xq](README.md) | 2026-12-13 20:42:47 EST |
| bob-cli--plans | [`bob-cli--plans@551ee62`](https://github.com/bobs-org/bob-cli--plans/commit/551ee6219fbb31ca63f0ac74bb7b439020a45e4a) | chore(plans): mark the note-stamp epic done | [bob-cli-xq](README.md) | 2026-12-13 20:43:19 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xq.3][1] | Need sibling phase status and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xq.3/README.md

<!-- sase:referenced-by:end -->
