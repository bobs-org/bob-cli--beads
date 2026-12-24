# Bead: bob-cli-15n — Show task TODOs as you type in Mac Capture

[Bead Pages](../README.md) / bob-cli-15n

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15e.w0--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15e.w0.md) · **Assignee:** `bob-cli-15n.land`
**Created:** 2026-12-23 22:33:20 EST
**Plan:** [202612/capture\_live\_todo\_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_live_todo_marks.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_live_todo_marks.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_live_todo_marks.md

<!-- sase:links:end -->

## Description

The draft and live preview match the idle agenda's TODO styling, each previewed task shows its own accurate count, and the Mac preview settles within 150 ms at p95 without changing editing or capture behavior.

## Notes

[2026-12-24T13:22:41Z · bob-cli-15n.land] LANDING REVIEW, 2026-12-24. Hold bob-cli-15n and standalone feature bob-cli-15f open. The epic has no parent, no separate DECISIONS choices and no NO COMMIT entries. I read the approved plan plan:202612/capture_live_todo_marks.md and all ten notes on the three closed phases. No --epic-symbol entries. No symvision recipe in this checkout.

Verified both pushed Rust changes (380623569 preview, d3f6c2a63 parse) and Mac 97f43478. The optional UTF-8 ranges come from the shared detector, with separate staged counts and faded closed tasks. No new grammar, arming, release or write policy. Reviewed the source, tests, negative-path checks, benchmark deviations, hosted editing and visual results. Mac tree 55bbd97c2997f494348b865aa15802660f823d78 matches green run 51579217889 as accepted by the phase's --landed gate. I checked the CI jobs, 42 render names and representative gold, clipped-width, armed, folded and faded cases. Master run 51591436025 had scripts green and macos queued at review. Recheck at landing.

Integration through CLI f4ceee3f8 and app 97f43478. Reviewed all 11 non-epic changes since 380623569 and overlap since plan creation. No later Mac change. On installed f354f4a1e all seven Mac parse fixtures matched, including the exact example. Isolated dry runs gave 2 on a new task, 3 after a note edit, a faded canceled source and no decoration on its notebook destination, one count alongside a relation label description, and just the authored child in Keep vector TT41. Vault bytes unchanged. Subsequent transfer completions and TT41 reuse the existing paths. No integration patch needed there.

Blockers under decisions:capture-keystrokes-have-latency-budgets and the approved plan. Phase 3 Mac preview-settled p95 was 186 ms pooled for new tasks (145 in the quiet pair) and 305/358/438 ms for 45/335/1014-line note edits. The old build also missed 150 ms, which does not waive acceptance. On athena the shared drawer scan occupied 24 of 25 sampled planner stacks on a 2500-line sibling case. The new StagedTodos::mark_new_tasks also compares full note text and scans prefixes per marked task. The editor tests cover mismatched bytes and clients but todosToPaint accepts any non-nil generation and picker restoration only checks text. Require current-generation deferred paint and restoration as planned. The child plan addresses these gaps. Before resuming this landing, recheck all descendants, both repositories and linked plans, the 150 ms gate per case, other lane budgets and both Swift gates. Once verified, separately close bob-cli-15f with both repositories' revisions, CI, Mac p95 and the example per the linked plan. Both updated builds are required.

Follow-up outcomes for the eventual close note. bob-cli-15n.1 #2 and .2 #2 are one copytree issue, +1 on bob-cli-13t with an isolated two-cache reproduction. The expired-vault part of .2 #2 is +1 on bob-cli-xk. For .3 #2 I added +1 and profile evidence to bob-cli-147 for shared large-note cost. No separate Mac latency task because it is required epic work. The original tag-only case remains with 147. For .3 #3 created ready bug bob-cli-15s with three CI PNGs and a link to bob-cli-wy. I confirmed faint punctuation in forced contrast and traced its color to b8b054fe1. On-device effect unverified. No other proposals or active-epic causes.

[2026-12-24T13:24:40Z · bob-cli-15n.land] Drift update before proposal. Reviewed Mac master f2189e95 (bob-cli-15m.1.5), which arrived after the first landing review. The new label-description prompt and preview refresh keep the task rows, spoken counts, TODO decoders and editor painting in place. Descriptions are relation metadata. The child should exercise returning from this prompt during a marked edit when changing scheduling. CLI master still f4ceee3f8.

[2026-12-24T13:25:38Z · bob-cli-15n.land] CI update. Master run 51591436025 on Mac 97f43478 ended in failure. The scripts job passed, macos job 159457508881 was canceled before any step, and GitHub annotations confirm no hosted runner was acquired (arm64 capacity). The prior verified identical-tree pass 51579217889 satisfies the files gate only. The bundle stamp on 97f43478 remains unverified. Per Scripts/macos-ci-check do not retry a superseded run. Later f2189e95 run 51594005430 is separate evidence. Added this occurrence to bob-cli-14c. No product test failed in the missed run.

[2026-12-24T15:27:42Z · bob-cli-15n.land] SECOND LANDING PASS, 2026-12-24 10:30. The child epic that note #1 mentions was staged at 08:25 but never adopted: a SASE update broke the land agent first. Nobody rejected it. I refreshed it and am proposing it again as 'Finish live TODO previews within the Mac latency budget' (parent_bead bob-cli-15n). Keep bob-cli-15n and bob-cli-15f open until it lands.

Rechecked: all three phases and their notes, both Rust commits and the Mac commit, no NO COMMIT entries, no --epic-symbol entries. The code gaps are real on bob-cli 2f94598b8 and Mac f2189e95. drawer_line_map rebuilds line spans and the Markdown index per task. mark_new_tasks compares and walks the whole note per task. todosToPaint accepts any non-nil generation. Installed f354f4a1e on a synthetic vault, p50 of a dry-run note edit in ms: siblings 17/44/182/355 at 45/335/1014/1500 lines, plain bullets 15/18/29/41, and TADO matches TODO. Mac timings were not repeated.

CI gap in note #3 is closed: master run 51594005430 is green on f2189e95 (macos and scripts), which contains 97f43478.

Drift since note #2: bob-cli b36229fa8 (root field) and 2f94598b8 (warning rows). Neither needs a patch. The TODO detector already uses the shared warning_kind, and 2f94598b8 adds recognize_drawer_header_in, the pattern the Rust phase should follow. No new Mac commit. bob-cli-15o.1 is in progress and also changes the Mac preview, so recheck it at the final landing.

Follow-up outcomes from note #1 still stand and I confirmed each bead: +1 on bob-cli-13t, bob-cli-xk, bob-cli-147 and bob-cli-14c, new bug bob-cli-15s. No proposal was declined and there are no new ones.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-15n.1](bob-cli-15n.1.md) | Map task TODOs to the exact draft in capture-parse | ✓ closed | medium | 2026-12-23 | 1 | 1 |
| [bob-cli-15n.2](bob-cli-15n.2.md) | Mark new task rows and final task diffs in capture previews | ✓ closed | medium | 2026-12-23 | 1 | 1 |
| [bob-cli-15n.3](bob-cli-15n.3.md) | Paint both surfaces in Mac Capture and verify the experience | ✓ closed | medium | 2026-12-23 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-15n: Show task TODOs as you type in Mac Capture [in_progress]"]
    n1["bob-cli-15n.1: Map task TODOs to the exact draft in capture-parse [closed]"]
    n2["bob-cli-15n.2: Mark new task rows and final task diffs in capture previews [closed]"]
    n3["bob-cli-15n.3: Paint both surfaces in Mac Capture and verify the experience [closed]"]
    n4["bob-cli-15n.4: Finish live TODO previews within the Mac latency budget [in_progress]"]
    n5["bob-cli-15n.4.1: Reuse each capture note's structure across task previews [closed]"]
    n6["bob-cli-15n.4.2: Keep TODO paint current and settle previews within 150 ms on the Mac [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n4 --> n5
    n4 --> n6
    n1 -.-> n3
    n2 -.-> n3
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15n.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15n.1/README.md) | [bob-cli-15n.1](bob-cli-15n.1.md) | 1 |
| [bbugyi200.athena.bob-cli-15n.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15n.2/README.md) | [bob-cli-15n.2](bob-cli-15n.2.md) | 1 |
| [bbugyi200.athena.bob-cli-15n.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15n.3.md) | [bob-cli-15n.3](bob-cli-15n.3.md) | 1 |
| [bbugyi200.athena.bob-cli-15n.4.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15n.4.1/README.md) | [bob-cli-15n.4.1](bob-cli-15n.4.1.md) | 1 |
| [bbugyi200.athena.bob-cli-15n.4.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15n.4.2.md) | [bob-cli-15n.4.2](bob-cli-15n.4.2.md) | 1 |
| [bbugyi200.athena.bob-cli-15n.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15n.land.md) | [bob-cli-15n](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`3806235`](https://github.com/bobs-org/bob-cli/commit/380623569e3dcd7b8bbc17ef5e7f3f51e0c7b921) | feat(capture): mark unfinished TODOs in capture results | [bob-cli-15n.2](bob-cli-15n.2.md) | 2026-12-24 00:33:02 EST |
| bob-cli | [`d3f6c2a`](https://github.com/bobs-org/bob-cli/commit/d3f6c2a63c779db0594f0681fa4a6f0b575062a8) | feat(capture): mark a draft's TODOs in capture-parse | [bob-cli-15n.1](bob-cli-15n.1.md) | 2026-12-24 05:27:11 EST |
| bob-mac-capture | [`bob-mac-capture@97f4347`](https://github.com/bobs-org/bob-mac-capture/commit/97f43478e2aac65d7aef817a74580a1e5c34f82f) | feat(capture): paint task TODOs in the draft and its preview | [bob-cli-15n.3](bob-cli-15n.3.md) | 2026-12-24 08:07:47 EST |
| bob-cli | [`88ffba2`](https://github.com/bobs-org/bob-cli/commit/88ffba244c2e08604d7991bf19a2d12c064ae43a) | perf(capture): read each note's structure once per task preview | [bob-cli-15n.4.1](bob-cli-15n.4.1.md) | 2026-12-24 12:19:48 EST |
| bob-mac-capture | [`bob-mac-capture@a6bb21c`](https://github.com/bobs-org/bob-mac-capture/commit/a6bb21caca54b69a2367b65e03750068b1b3b6d2) | perf(capture): settle previews within 150 ms and keep TODO paint current | [bob-cli-15n.4.2](bob-cli-15n.4.2.md) | 2026-12-24 14:49:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15n.1][1] | Need epic decisions | 1 |
| read-by | [agent:bob-cli-15n.2][2] | Need the epic decisions and notes | 1 |
| read-by | [agent:bob-cli-15n.4.1][3] | Need the ancestor epic context | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15n.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15n.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15n.4.1/README.md

<!-- sase:referenced-by:end -->
