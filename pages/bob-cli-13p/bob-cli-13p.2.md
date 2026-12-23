# Bead: bob-cli-13p.2 — Ask before capture arms a task with TODOs

[Bead Pages](../README.md) / [bob-cli-13p](README.md) / bob-cli-13p.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.kg--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.kg.md) · **Assignee:** `bob-cli-13p.2` · **Size:** medium
**Created:** 2026-12-22 16:25:55 EST · **Closed:** 2026-12-22 20:38:03 EST
**Plan:** [202612/task\_todos\_2.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_todos_2.md)

## Description

gate: make bob capture refuse to newly arm a task that has TODOs until the preview digest is passed back, and report the same facts in dry runs.

## Notes

[2026-12-22T23:39:35Z · bob-cli-13p.2] PROPOSED FOLLOW-UP: The mail-close guard misses a Gmail Task when a merged task sits below it in the same note — src/native/capture/mail_close.rs (block_has_wikilink, is_merge_retirement) uses NoteTask.block_end, a byte offset, as a line index, so a task block runs to the end of the note. Reproduced on the clean base: job.md with an open Gmail Task ^yogi and, below it, a canceled task with "- **LINKS:** merged into [[job#^yogi]]"; `bob capture -d -- "!job:yogi"` reports no mail_close. Without the lower task it does.

[2026-12-23T01:37:35Z · bob-cli-13p.2] PROPOSED FOLLOW-UP: Capture is slow on very large notes — tagging one stored task (`bob capture -d -- "@work+ship %o:agent"`) in a 172 KB note of 1,500 tasks takes about 1.8 s on the clean base build d28bf06f2, far over the 150 ms preview budget; an 11 KB note of 100 tasks takes about 34 ms, so the cost grows faster than the note. The TODO check adds about 2.5 ms on the small note and no measurable share on the large one.

[2026-12-23T01:38:03Z · bob-cli-13p.2] bob capture now refuses to newly arm a task that has TODOs until --agent-todos/-A gets the preview digest, and dry runs report the same agent_todo object. Verified: just check exit 0 (fmt, clippy gate, all 54 test binaries); just docs-check passes, CLI reference regenerated. New tests cover arming.json through the shared report, new tasks (%o:agent, #AGENT, template), stored tasks, recipes, %c and later-item markers, moves with a renamed ID, mixed batches, recurring spawns (! and x!), carries, mail-close plus TODOs, signed-agent refusal first, no partial writes, a later minute, a change past character 120, the printed command run in a shell, and byte equality with an ordinary write. Bench on apollo, interleaved with a baseline control, 100 runs: p95 of all seven lanes within +2% of base with equal payload sizes; a dry run that asks is 41.1 ms p95 vs 40.2 ms and adds 520 bytes. No Mac run. Details in docs/develop/capture-performance.md. Two PROPOSED FOLLOW-UP notes recorded, both reproduced on the base build.

## Dependencies

- **Depends on:** [bob-cli-13p.1](bob-cli-13p.1.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13p.3](bob-cli-13p.3.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13p.6](bob-cli-13p.6.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13p.9](bob-cli-13p.9.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13p.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.2/README.md) | [bob-cli-13p.2](bob-cli-13p.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2633133`](https://github.com/bobs-org/bob-cli/commit/2633133b0a24b504ae54157dc3beef7778f82fd6) | feat(capture)!: ask before arming a task that has TODOs | [bob-cli-13p.2](bob-cli-13p.2.md) | 2026-12-22 21:45:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13p.11][1] | Need sibling phase notes for acceptance | 1 |
| read-by | [agent:bob-cli-13p.2][2] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-13p.3][3] | Prior phase notes | 1 |
| read-by | [agent:bob-cli-13p.6][4] | Sibling phase notes for context | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.11/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.6/README.md

<!-- sase:referenced-by:end -->
