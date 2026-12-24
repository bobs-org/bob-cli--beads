# Bead: bob-cli-15n.2 — Mark new task rows and final task diffs in capture previews

[Bead Pages](../README.md) / [bob-cli-15n](README.md) / bob-cli-15n.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15e.w0--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15e.w0.md) · **Assignee:** `bob-cli-15n.2` · **Size:** medium
**Created:** 2026-12-23 22:33:21 EST · **Closed:** 2026-12-24 00:31:56 EST
**Plan:** [202612/capture\_live\_todo\_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_live_todo_marks.md)

## Description

preview-marks: Annotate staged task text and task headlines with the agenda's marks and counts. Own preview contract tests, preview docs, and the dry-run benchmarks.

## Notes

[2026-12-24T04:45:09Z · bob-cli-15n.2] BENCHMARKS (dry-run lanes, athena, real vault read-only). Base ada0801c9 release build, candidate the same commit plus this phase. 3 paired runs of scripts/dev/bench_capture -w 2 -r 20, 60 samples per binary, host load 29-35.
lane: base p50/p95 > candidate p50/p95 ms; stdout bytes
plain: 14.3/21.8 > 14.3/19.0; 989 > 989
typed: 25.5/36.6 > 25.4/32.6; 1393 > 1393
routed: 17.7/26.2 > 18.0/29.7; 975 > 975
link: 55.6/81.0 > 56.5/66.4; 2243 > 2243
link-draft, the plan's example (2 TODOs): 14.3/23.7 > 15.1/29.5; 1316 > 1469
link-draft, 121-line draft (41 TODOs): 17.1/223.4 > 18.1/82.1; 13066 > 15604
link-draft, note on an existing task (2 TODOs, 1011-line note): 65.2/277.1 > 66.0/91.9; 2539 > 2698
Read p50, not p95: the p95 outliers are host load and hit both binaries. JSON checked per payload: equal to base once the new fields are removed, and the marks and pills are there.
Two differences from the plan's commands. The example ran without %o:agent, because an agent session may not request agents even in a dry run; the armed pill is covered on synthetic vaults. XDG_CACHE_HOME pointed at a small private cache, see the follow-up.

[2026-12-24T04:45:17Z · bob-cli-15n.2] PROPOSED FOLLOW-UP: bench_capture copies the whole live Bob cache for each binary — on athena ~/.cache/bob-cli/vault-cache holds 178,918 files (2.0 GB), so one lane had not finished after 4 minutes on a busy host. With XDG_CACHE_HOME set to a small private cache the same lane takes about 4 seconds. Seed only the entries for BOB_DIR, and check whether vault-cache ever drops entries for vaults that are gone.

[2026-12-24T05:31:56Z · bob-cli-15n.2] preview_rows[] and task_blocks[].lines[] now carry todo_marks, plus todo on each task's own line, nested tasks included. A new task without rows (a project's ^prj) carries task_line_todo_marks and todo on its item. For bob-cli-15n.3: when a task has a card in task_blocks, its count is on the card only and the item's rows keep just their marks; a new task that waits on another in the same draft does get a card. Verified: sase tool run check passed on 78cb17087 plus this change (run 173ee6b0beac00879b1b775d71b966db); afterwards only a leftover setup in one test was removed, and the 19 new library tests passed again. just docs-check passed. The tests preview and write each draft, then compare every mark and count with the detector on the written note, and check one detector read per relevant note. Dry-run benchmarks are in the notes: same bytes and no measurable cost without a TODO, about 1 ms at the median with one.

## Dependencies

- **Blocks:** [bob-cli-15n.3](bob-cli-15n.3.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15n.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15n.2/README.md) | [bob-cli-15n.2](bob-cli-15n.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`3806235`](https://github.com/bobs-org/bob-cli/commit/380623569e3dcd7b8bbc17ef5e7f3f51e0c7b921) | feat(capture): mark unfinished TODOs in capture results | [bob-cli-15n.2](bob-cli-15n.2.md) | 2026-12-24 00:33:02 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15n.2][1] | Need the phase scope and design file | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15n.2/README.md

<!-- sase:referenced-by:end -->
