# Bead: bob-cli-wc.8.5.1 — Record-note comma rewrite loads the record policy (bob-cli)

[Bead Pages](../README.md) / [bob-cli-wc.8.5](bob-cli-wc.8.5.md) / bob-cli-wc.8.5.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wc.8.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.land.md) · **Assignee:** `bob-cli-wc.8.5.1` · **Size:** small
**Created:** 2026-12-10 00:54:55 EST · **Closed:** 2026-12-10 01:53:43 EST
**Plan:** [202612/record\_links\_finish.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_links_finish.md)

## Description

record-comma-rewrite: make bob capture-rewrite load the album record policy for a comma or + on record-note text, so it returns the record_ref alias and tip instead of parent_task. Add record lanes to scripts/dev/bench_capture and bench before and after. Correct the capture-rewrite help and the docs/capture.md tip sentence.

## Notes

[2026-12-10T06:24:49Z · bob-cli-wc.8.5.1] Verified: capture-rewrite loads record_policy_for_draft for a comma or + when candidate_dirs is non-empty. CLI: @eat/nagi note comma returns alias.id record_ref and text +; glued hello, stays literal; @cash, stays parent_task; typed + on record text tips record_ref with where "on a record note"; no-route Buy milk comma/plus does not create a vault. Bench (athena, warm, 5 runs, BOB_DIR=~/bob): rewrite-record-comma p95 5.711ms before (parent_task, no album-head read) to 9.406ms after (record_ref, intended bounded read); complete-record-ref p95 12.701ms to 13.549ms (+6.7%). just docs-check passed. record_ref unreleased vs v0.8.0 (21d00ce3 not ancestor).

[2026-12-10T06:53:43Z · bob-cli-wc.8.5.1--1] Closed by explicit `sase stitch create -B close` after create_commit landed 9f3c0f2c ("fix(capture): load the record policy for record-note comma rewrites"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-wc.8.5.1` if more work remains.

## Dependencies

- **Blocks:** [bob-cli-wc.8.5.3](bob-cli-wc.8.5.3.md) ✓ · ⧖ 2026-12-10

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wc.8.5.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.1.md) | [bob-cli-wc.8.5.1](bob-cli-wc.8.5.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9f3c0f2`](https://github.com/bobs-org/bob-cli/commit/9f3c0f2c0211f9042160ab1970d1d92b1f46474b) | fix(capture): load the record policy for record-note comma rewrites | [bob-cli-wc.8.5.1](bob-cli-wc.8.5.1.md) | 2026-12-10 01:53:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.8.5.1--1][1] | Need current phase status and remaining work after failed host completion | 1 |
| read-by | [agent:bob-cli-wc.8.5.3--2][2] | Need close-note format from sibling phase 8.5.1 | 1 |
| read-by | [agent:bob-cli-wc.8.5.land][3] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-wc.8.5.land--2][4] | Reread child phase notes before landing and ancestor review | 1 |
| read-by | [agent:bob-cli-wc.8.5.land--3][4] | Verify the performance phase outcomes and evidence before closing the epic | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.3.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.5.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.land.md

<!-- sase:referenced-by:end -->
