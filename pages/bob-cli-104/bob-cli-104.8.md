# Bead: bob-cli-104.8 — Split the capture and protocol contracts out of the json-outputs reference page

[Bead Pages](../README.md) / [bob-cli-104](README.md) / bob-cli-104.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.61.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.61.plan.md) · **Assignee:** `bob-cli-104.8` · **Size:** medium
**Created:** 2026-12-16 09:14:42 EST · **Closed:** 2026-12-16 16:30:08 EST
**Plan:** [202612/ranked\_beads\_fix\_train.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ranked_beads_fix_train.md)

## Description

json-outputs-split: move the capture and protocol helper family to its own reference page, keep every inbound anchor working, restore word headroom, and document the two missing capture contracts (bob-cli-s2).

## Notes

[2026-12-16T21:29:51Z · bob-cli-104.8] Verified json-outputs-split (bob-cli-s2). Split docs/reference/json-outputs.md (5996 words, 9 explicit anchors) into json-outputs.md (3310 words, 2690 headroom) plus new docs/reference/json-capture.md (2942 words, 3058 headroom). Moved the Capture and protocol helpers family verbatim (table, capture snooze, record notes, album/record/area/notebook/project/task-log/bank reports, session edits, move-choice, inbox-routing, mail-close, similar-task results) with all 9 explicit {#...} anchors preserved plus new {#task-type-tag-teaching}; old page keeps a pointer section under the same ## heading. Updated mkdocs.yml nav, docs/reference/index.md (trimmed to 396/400 hub words), and 16 inbound anchors across docs/capture.md, records.md, notebooks.md, bank.md, log-recall.md, areas.md (meeting-notes #references-jobs-keep-plugins-and-status stays, section unmoved). Documented the two yz.3-missing contracts from code (TaskTypeRewrite in capture_complete/model.rs:1016, edge_tag_teaching in capture_language/directive.rs:714, attach_edge_tag_teaching in capture_parse.rs:1467) with live-verified bob capture-parse/complete #hide examples. Failing-before: just docs-check failed lint on reference/index.md hub budget (403/400) after adding the nav bullet; fixed by trimming. Passing-after: just docs-check exit=0, all implemented gates passed (449 docs tests). No --epic-symbol leftovers. Work left uncommitted for land agent; did not close bob-cli-s2. just check (Rust) not run: no Rust files touched.

[2026-12-16T21:30:08Z · bob-cli-104.8] json-outputs-split done: new docs/reference/json-capture.md holds the capture/protocol family with all 9 explicit anchors preserved plus task-type tag teaching contracts; json-outputs.md is a pointer at 3310 words; just docs-check passes with 2690/3058 words headroom and no broken anchors. Work uncommitted for land agent.

## Dependencies

- **Depends on:** [bob-cli-104.7](bob-cli-104.7.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-104.9](bob-cli-104.9.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-104.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.8/README.md) | [bob-cli-104.8](bob-cli-104.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`09bcf91`](https://github.com/bobs-org/bob-cli/commit/09bcf91d56db6677740dc5c0f8334de713bbc3ee) | docs(reference): split capture JSON outputs into json-capture page | [bob-cli-104.8](bob-cli-104.8.md) | 2026-12-16 16:31:37 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-104.8][1] | Need phase notes and remaining work | 2 |
| read-by | [agent:bob-cli-104.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.8/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-104.land.md

<!-- sase:referenced-by:end -->
