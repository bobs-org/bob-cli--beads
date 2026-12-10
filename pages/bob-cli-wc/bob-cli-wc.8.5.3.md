# Bead: bob-cli-wc.8.5.3 — Mac record\_ref behavior proven against real bob replies (bob-mac-capture)

[Bead Pages](../README.md) / [bob-cli-wc.8.5](bob-cli-wc.8.5.md) / bob-cli-wc.8.5.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wc.8.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.land.md) · **Assignee:** `bob-cli-wc.8.5.3` · **Size:** medium
**Created:** 2026-12-10 00:54:55 EST · **Closed:** 2026-12-10 03:43:15 EST
**Plan:** [202612/record\_links\_finish.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_links_finish.md)

## Description

mac-record-real-replies: in bob-mac-capture, restore the real exact-stem fixture and make Return submit with bob's open, unselected record_ref list. Prove comma restore and every A9 state against real bob rewrite replies, add a true pre-e65a72d decoder test, and make the fixtures reproducible. Fix the docs and the app-built Links text, then pass the macOS gate and an exact-SHA CI run.

## Notes

[2026-12-10T07:38:51Z · bob-cli-wc.8.5.3] PENDING CHECKS: Mac latency report (Scripts/capture-perf-report) and the end-to-end record pass need grammar-48 bob with record-comma-rewrite installed on the Mac; bob is not on PATH there. Scratch typecheck skipped: roost had ~5m left.

[2026-12-10T08:42:35Z · bob-cli-wc.8.5.3--2] portable-check 3312 passed; docs-check passed; macos-ci-check exact-SHA green (snapshot cffd18e66e65e86b0c6798628c5bbf32ed0856dd, run https://github.com/bobs-org/bob-mac-capture/actions/runs/48501904537, Test/Bundle/Launch smoke/Install all ok); latency/e2e pending (no grammar-48 bob on Mac PATH); scratch typecheck skipped. Parent-task commas do not arm record_ref restore; paste assertion ignores the warmup xx rewrite.

[2026-12-10T08:43:15Z · bob-cli-wc.8.5.3--2] portable-check 3312 passed; docs-check passed; macos-ci-check exact-SHA green (snapshot cffd18e66e65e86b0c6798628c5bbf32ed0856dd, run https://github.com/bobs-org/bob-mac-capture/actions/runs/48501904537); latency/e2e pending (no bob on Mac PATH); scratch typecheck skipped.

## Dependencies

- **Depends on:** [bob-cli-wc.8.5.1](bob-cli-wc.8.5.1.md) ✓ · ⧖ 2026-12-10

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wc.8.5.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.3.md) | [bob-cli-wc.8.5.3](bob-cli-wc.8.5.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@2d41843`](https://github.com/bobs-org/bob-mac-capture/commit/2d41843ee1290a2c3e69c49f0bc0cc6721ea208b) | test(capture): prove record\_ref Return, comma, and A9 against real bob | [bob-cli-wc.8.5.3](bob-cli-wc.8.5.3.md) | 2026-12-10 03:43:57 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.8.5.3--2][1] | Finish 8.5.3 after green macos-ci-check; need close-note context and existing notes | 1 |
| read-by | [agent:bob-cli-wc.8.5.land--2][2] | Reread child phase notes before landing and ancestor review | 1 |
| read-by | [agent:bob-cli-wc.8.5.land--3][2] | Verify Mac fixture and focused-test results before closing the epic | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.3.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.land.md

<!-- sase:referenced-by:end -->
