# Bead: bob-cli-sd.9.1.4 — Complete moving-label delegation and integration coverage

[Bead Pages](../README.md) / [bob-cli-sd.9.1](bob-cli-sd.9.1.md) / bob-cli-sd.9.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-sd.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.9.md) · **Assignee:** `bob-cli-sd.9.1.4` · **Size:** medium
**Created:** 2026-12-01 16:41:15 EST · **Closed:** 2026-12-01 20:11:14 EST
**Plan:** [202612/obsidian\_moving\_relations.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/obsidian_moving_relations.md)

## Description

commit: connect explicit relation gestures to ID prompts, preview/reconfirmation, successor picks, apply, complete guarded Undo, and one review settle; document and deploy the finished integration.

## Notes

[2026-12-02T01:11:01Z · bob-cli-sd.9.1.4] PROPOSED FOLLOW-UP: rustfmt --check tests/cli/task_relate.rs still fails on clean origin/master (digest.chars().all chain and two run_relate arg arrays at ~1080, 1114, 1138). Reproduced on HEAD 2cceb14 / bob-cli origin/master with no local edits to that file. Closed tracker bob-cli-24 is obsolete; parent epic bob-cli-sd.9.1 already records this remainder from 9.1.2.

[2026-12-02T01:11:14Z · bob-cli-sd.9.1.4] Verified moving-label commit: 429b mixin dispatches explicit add/relabel cancel/complete through api.taskRelate (legacy JS only for verified-zero/already-closed); ID-prompt resume/abort; none-or-explicit picks; MD-P32 notice; guarded Undo relate with all-file changed-since (edited dependent withholds every restore); one settleReviewOrigin after success. 26 commit tests + 11 move/guard tests; npm run validate; BOB_CLI_DIR docs-check; cargo test task_relate::moving_cancel_and_complete_match_capture_and_reconcile_is_noop; nav 2.112.0 deployed via protected-deploy recovery (ff-merged 2cceb14, then same-checkout dirty sync, no -F). Epic-symbols: none.

## Dependencies

- **Depends on:** [bob-cli-sd.9.1.3](bob-cli-sd.9.1.3.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.9.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.9.1.4/README.md) | [bob-cli-sd.9.1.4](bob-cli-sd.9.1.4.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`253ea95`](https://github.com/bobs-org/bob-cli/commit/253ea959b7a21c56469e046df5f75a9f60acdbf2) | docs(task-relations): mark Obsidian moving-label delegation as implemented | [bob-cli-sd.9.1.4](bob-cli-sd.9.1.4.md) | 2026-12-01 20:12:32 EST |
| bob-plugins | [`bob-plugins@98c03eb`](https://github.com/bobs-org/bob-plugins/commit/98c03eb476c5c9cb3bd7797c3234cbfe01162c15) | feat(nav): delegate moving cancel and complete to bob task relate | [bob-cli-sd.9.1.4](bob-cli-sd.9.1.4.md) | 2026-12-01 20:13:17 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sd.9.1.4][1] | Need the phase scope and design file | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.9.1.4/README.md

<!-- sase:referenced-by:end -->
