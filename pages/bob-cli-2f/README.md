# Bead: bob-cli-2f — Split the ten largest Rust files into modules of at most 1500 lines

[Bead Pages](../README.md) / bob-cli-2f

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.2u` · **Assignee:** `bob-cli-2f.land`
**Created:** 2026-09-28 16:49:29 EDT · **Closed:** 2026-09-28 21:25:13 EDT
**Plan:** [202609/split\_largest\_rust\_files.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202609/split_largest_rust_files.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/split_largest_rust_files.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202609/split_largest_rust_files.md

<!-- sase:links:end -->

## Description

Each of the ten largest Rust source files in bob-cli is split into cohesive modules in which every resulting file has at most 1500 lines. Behavior does not change, the test count stays the same, and `just all` stays green after every phase.

## Notes

[2026-09-29T01:25:13Z · bob-cli-2f.land] LAND VERIFICATION (bob-cli-2f.land). Step 1: read all 10 closed phase beads and their notes, and reviewed epic commits 7d1c8dd, e73e2e9, e73900e, 836e0a8, 2307179, a89dff8, 0abb2bd, 65a3917, 410973b and f8b03c2. None of the ten targets remains as one file: tests/cli.rs became tests/cli/ (53 files, max 1173); capture/ max 1269; capture_language/ max 1336; highlights_ref/ max 1369 (the untouched create.rs); dataview.rs root is 131 lines and every file the split added under dataview/ is <=1500 (the pre-existing dataview/tasks/parse.rs at 2043 is outside scope); task_status_hooks/ max 931; projects/ max 766; collect_done/ max 932; task_status_groups/ max 955; capture_pomodoro_close/ max 972. Tests preserved: the sorted #[test] fn-name list is byte-identical between pre-epic base c603111 and HEAD (1794 tests), assert!/assert_eq!/assert_ne!/assert_matches! counts are identical (9096), and include_str! counts are identical (13). No stale old-file references remain in src/tests/docs. Phase 3's verification note #1 was lost to a literal '@/tmp/bead_note.txt' argument, so I re-verified that phase by hand: module docs name capture/, 22 files, all <=1500. Epic-caused defect fixed while landing: bob-cli-2f.10 re-exported every pub(crate) item from capture_pomodoro_close/mod.rs, which left 3 new unused_imports warnings (10 names). Those broke the plan's no-new-warnings rule, so I narrowed the re-exports to the 16 names callers actually use; tests import through submodule paths. Clippy now matches base c603111 exactly (17 lib warnings, 1 pre-existing cli deny), cargo build emits 0 warnings, cargo fmt --check passes, cargo test passes 1794/1794 (1139 lib + 515 cli + the rest), and cargo package --list includes all 53 tests/cli files. Step 2 (integration): no non-epic commits have landed since the epic started (c603111 predates epic creation and only touched gkeep), and origin/master == HEAD, so nothing needed integrating. The one conflict is that bob-cli-28's never-committed closeout plan cites tests/cli.rs, which this epic removed; I recorded the new path on bob-cli-28. Step 3 (follow-ups): (a) the '|| true' overly_complex_bool_expr deny at tests/cli/capture/pomodoro_name.rs:808 (proposed by .1/.4/.5/.6/.7/.8/.9/.10) predates the epic (22abed4, bob-cli-28.1) and is causally owned by active epic bob-cli-28, so I added a DISCOVERED ISSUE note there and filed no task. (b) The 17 pre-existing clippy warnings (proposed by .6/.7) duplicate bob-cli-v, so I added a +1 with the post-split locations. (c) The capture_pomodoro_close unused re-exports (proposed by .10) were caused by the epic and are fixed in this landing, so no task was filed. The epic has no --epic-symbol entries, and this repo has no just check or just symvision recipe.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-2f.1](bob-cli-2f.1.md) | Split tests/cli.rs | ✓ closed | large | 2026-09-28 | 1 | 1 |
| [bob-cli-2f.10](bob-cli-2f.10.md) | Split src/native/capture\_pomodoro\_close.rs | ✓ closed | large | 2026-09-28 | 1 | 1 |
| [bob-cli-2f.2](bob-cli-2f.2.md) | Split src/native/capture.rs | ✓ closed | large | 2026-09-28 | 1 | 1 |
| [bob-cli-2f.3](bob-cli-2f.3.md) | Split src/native/capture\_language.rs | ✓ closed | large | 2026-09-28 | 1 | 1 |
| [bob-cli-2f.4](bob-cli-2f.4.md) | Split src/native/highlights\_ref/mod.rs | ✓ closed | large | 2026-09-28 | 1 | 1 |
| [bob-cli-2f.5](bob-cli-2f.5.md) | Split src/native/dataview.rs | ✓ closed | large | 2026-09-28 | 1 | 1 |
| [bob-cli-2f.6](bob-cli-2f.6.md) | Split src/native/task\_status\_hooks.rs | ✓ closed | large | 2026-09-28 | 1 | 1 |
| [bob-cli-2f.7](bob-cli-2f.7.md) | Split src/native/projects.rs | ✓ closed | large | 2026-09-28 | 1 | 1 |
| [bob-cli-2f.8](bob-cli-2f.8.md) | Split src/native/collect\_done.rs | ✓ closed | large | 2026-09-28 | 1 | 1 |
| [bob-cli-2f.9](bob-cli-2f.9.md) | Split src/native/task\_status\_groups.rs | ✓ closed | large | 2026-09-28 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-2f: Split the ten largest Rust files into modules of at most 1500 lines [closed]"]
    n1["bob-cli-2f.1: Split tests/cli.rs [closed]"]
    n2["bob-cli-2f.10: Split src/native/capture_pomodoro_close.rs [closed]"]
    n3["bob-cli-2f.2: Split src/native/capture.rs [closed]"]
    n4["bob-cli-2f.3: Split src/native/capture_language.rs [closed]"]
    n5["bob-cli-2f.4: Split src/native/highlights_ref/mod.rs [closed]"]
    n6["bob-cli-2f.5: Split src/native/dataview.rs [closed]"]
    n7["bob-cli-2f.6: Split src/native/task_status_hooks.rs [closed]"]
    n8["bob-cli-2f.7: Split src/native/projects.rs [closed]"]
    n9["bob-cli-2f.8: Split src/native/collect_done.rs [closed]"]
    n10["bob-cli-2f.9: Split src/native/task_status_groups.rs [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n1 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n8
    n8 -.-> n9
    n9 -.-> n10
    n10 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-2f.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-2f.1.md) | [bob-cli-2f.1](bob-cli-2f.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-2f.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-2f.10.md) | [bob-cli-2f.10](bob-cli-2f.10.md) | 1 |
| [bbugyi200.apollo.bob-cli-2f.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-2f.2.md) | [bob-cli-2f.2](bob-cli-2f.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-2f.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-2f.3.md) | [bob-cli-2f.3](bob-cli-2f.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-2f.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-2f.4.md) | [bob-cli-2f.4](bob-cli-2f.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-2f.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-2f.5.md) | [bob-cli-2f.5](bob-cli-2f.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-2f.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-2f.6.md) | [bob-cli-2f.6](bob-cli-2f.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-2f.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-2f.7.md) | [bob-cli-2f.7](bob-cli-2f.7.md) | 1 |
| [bbugyi200.apollo.bob-cli-2f.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-2f.8.md) | [bob-cli-2f.8](bob-cli-2f.8.md) | 1 |
| [bbugyi200.apollo.bob-cli-2f.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-2f.9.md) | [bob-cli-2f.9](bob-cli-2f.9.md) | 1 |
| [bbugyi200.apollo.bob-cli-2f.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-2f.land/README.md) | [bob-cli-2f](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`7d1c8dd`](https://github.com/bobs-org/bob-cli/commit/7d1c8dd3054fd30f6e4f5a15e2dc61c42c3b2593) | refactor(tests): split tests/cli.rs into tests/cli/ target with support and per-command modules | [bob-cli-2f.1](bob-cli-2f.1.md) | 2026-09-28 17:22:16 EDT |
| bob-cli | [`e73e2e9`](https://github.com/bobs-org/bob-cli/commit/e73e2e985b855f451ed2c41e4581b3200c161674) | refactor(capture): split capture executor into directory modules | [bob-cli-2f.2](bob-cli-2f.2.md) | 2026-09-28 17:43:48 EDT |
| bob-cli | [`e73900e`](https://github.com/bobs-org/bob-cli/commit/e73900e386cdbf3235ac1f9ab9e1be147e13b09a) | refactor(capture): split capture\_language grammar into focused modules | [bob-cli-2f.3](bob-cli-2f.3.md) | 2026-09-28 18:04:43 EDT |
| bob-cli | [`836e0a8`](https://github.com/bobs-org/bob-cli/commit/836e0a88564081a58b61e11f5767b01e4e0f30f0) | refactor(highlights-ref): split mod.rs into submodules under 1500 lines | [bob-cli-2f.4](bob-cli-2f.4.md) | 2026-09-28 18:34:52 EDT |
| bob-cli | [`2307179`](https://github.com/bobs-org/bob-cli/commit/2307179cd17439fc6bb2a14eecbc842189ab0199) | refactor(dataview): split query module into cohesive submodules | [bob-cli-2f.5](bob-cli-2f.5.md) | 2026-09-28 19:08:56 EDT |
| bob-cli | [`a89dff8`](https://github.com/bobs-org/bob-cli/commit/a89dff84d9d5c07662bd1482aa0ca78d08e6c09c) | refactor(task-status-hooks): split engine into directory module under 1500 lines | [bob-cli-2f.6](bob-cli-2f.6.md) | 2026-09-28 19:32:17 EDT |
| bob-cli | [`0abb2bd`](https://github.com/bobs-org/bob-cli/commit/0abb2bd6f45cd587fc0d66f1e1f8af096b751b61) | refactor(projects): split command into directory module under 1500 lines | [bob-cli-2f.7](bob-cli-2f.7.md) | 2026-09-28 19:51:32 EDT |
| bob-cli | [`65a3917`](https://github.com/bobs-org/bob-cli/commit/65a39179b278f4eee9d6cd8b0e44432e52dfbf13) | feat(collect-done): split collect\_done.rs into directory module | [bob-cli-2f.8](bob-cli-2f.8.md) | 2026-09-28 20:19:28 EDT |
| bob-cli | [`410973b`](https://github.com/bobs-org/bob-cli/commit/410973bfb7449f2c01d3bcefd60927c4a42a4964) | feat(task-status): split task\_status\_groups.rs into four modules | [bob-cli-2f.9](bob-cli-2f.9.md) | 2026-09-28 20:48:37 EDT |
| bob-cli | [`f8b03c2`](https://github.com/bobs-org/bob-cli/commit/f8b03c2bc696c6020a1d246cd29d555e54c6fa1b) | refactor(native): split capture\_pomodoro\_close into directory module | [bob-cli-2f.10](bob-cli-2f.10.md) | 2026-09-28 21:17:06 EDT |
| bob-cli | [`6260300`](https://github.com/bobs-org/bob-cli/commit/626030001814e5b4f1cb6ea7e0cdc532c9446068) | fix(capture-pomodoro-close): narrow parent re-exports to used paths | [bob-cli-2f](README.md) | 2026-09-28 21:26:20 EDT |
| bob-cli--plans | [`bob-cli--plans@33c191a`](https://github.com/bobs-org/bob-cli--plans/commit/33c191ad789280d4eeab90c6d93bd481a01eb619) | chore(plans): mark split\_largest\_rust\_files plan done after bob-cli-2f landing | [bob-cli-2f](README.md) | 2026-09-28 21:26:45 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-2f.land][1] | Need the epic scope, children, and linked plan file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-2f.land/README.md

<!-- sase:referenced-by:end -->
