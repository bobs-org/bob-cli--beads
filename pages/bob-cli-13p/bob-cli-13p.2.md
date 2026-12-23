# Bead: bob-cli-13p.2 — Ask before capture arms a task with TODOs

[Bead Pages](../README.md) / [bob-cli-13p](README.md) / bob-cli-13p.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.kg--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.kg.md) · **Assignee:** `bob-cli-13p.2` · **Size:** medium
**Created:** 2026-12-22 16:25:55 EST
**Plan:** [202612/task\_todos\_2.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_todos_2.md)

## Description

gate: make bob capture refuse to newly arm a task that has TODOs until the preview digest is passed back, and report the same facts in dry runs.

## Notes

[2026-12-22T23:39:35Z · bob-cli-13p.2] PROPOSED FOLLOW-UP: The mail-close guard misses a Gmail Task when a merged task sits below it in the same note — src/native/capture/mail_close.rs (block_has_wikilink, is_merge_retirement) uses NoteTask.block_end, a byte offset, as a line index, so a task block runs to the end of the note. Reproduced on the clean base: job.md with an open Gmail Task ^yogi and, below it, a canceled task with "- **LINKS:** merged into [[job#^yogi]]"; `bob capture -d -- "!job:yogi"` reports no mail_close. Without the lower task it does.

## Dependencies

- **Depends on:** [bob-cli-13p.1](bob-cli-13p.1.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13p.3](bob-cli-13p.3.md) ◐ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13p.6](bob-cli-13p.6.md) ◐ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13p.9](bob-cli-13p.9.md) ◐ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13p.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.2/README.md) | [bob-cli-13p.2](bob-cli-13p.2.md) | 0 |
