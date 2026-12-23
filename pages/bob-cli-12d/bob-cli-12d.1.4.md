# Bead: bob-cli-12d.1.4 — Show a and its count in the Mac idle agenda

[Bead Pages](../README.md) / [bob-cli-12d.1](bob-cli-12d.1.md) / bob-cli-12d.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-12d--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-12d.md) · **Assignee:** `bob-cli-12d.1.4` · **Size:** medium
**Created:** 2026-12-22 00:06:36 EST · **Closed:** 2026-12-22 19:14:28 EST
**Plan:** [202612/agent\_walk.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_walk.md)

## Description

capture: In bob-mac-capture, decode the optional `agent_walk` object and render `a` with its hue and count in selector order, tolerate older Bob versions, update docs and pass the macOS checks.

## Notes

[2026-12-22T08:55:59Z · bob-cli-12d.1.4] PROGRESS: the a mark is implemented and checked in the bob-mac-capture workspace clone, not landed. It is layered on the unlanded bob-cli-129.1.3 snapshot (CI run 50998467093), as the plan requires, and waits for that to land. Checked: 3733 portable tests on athena; swift format lint exit 0; docs-check; scratch Mac release bundle; BobMacCaptureTests typecheck; 15 hosted title-row tests and renders run on the Mac through a scratch XCTest shim. Not done: rebase onto the landed t commit, Scripts/macos-ci-check, push, exact-SHA macOS CI. Finding: five two-digit marks plus Keep, off-clock and stale text at 620 pt cut Today to T..., so Today is now fixed-size and the stale caption shortens instead. Larger type cannot be exercised: the title render is byte-identical at dynamicTypeSize accessibility2 on macOS.

[2026-12-22T10:19:07Z · bob-cli-12d.1.4--1] PROGRESS: rebased onto the landed t commit 64eb0e17; the dirty tree in the bob-mac-capture clone is only the a mark. Passed on that tree: portable-check (3765 tests, 2 skipped, 0 failures), docs-check, Mac typecheck-tests, 15 title-row tests through the scratch XCTest shim, Mac bundle. Not done: Scripts/macos-ci-check, landing, exact-SHA macOS CI.

[2026-12-22T13:05:27Z · bob-cli-12d.1.4--2] PROGRESS: the first macOS gate (CI run 51032513757) ended incomplete, exit 2: no hosted macOS runner picked the job up on any of its three attempts, so no test ran. Its ci/precommit ref is deleted. Master then moved to 16cfba19 (Mac tests in two shards; no Swift changed), so the dirty a-mark tree now sits on that commit, with its delta unchanged. New test classes run in shard 2 by default, so .github/test-shard-1.txt needs no edit. Passed on the new base: just check-scripts. Not rerun, because no Swift or a-mark docs changed: portable-check, docs-check, Mac typecheck and bundle. Not done: a green Scripts/macos-ci-check, landing, exact-SHA macOS CI.

[2026-12-22T14:51:53Z · bob-cli-12d.1.4--3] PROGRESS: the second macOS gate exited 2 on a GitHub API rate limit, but its CI run 51065017264 kept going on the exact a-mark files (tree 90bfa4c7 on 16cfba19): test (1/2), test (2/2) and check passed; package was cancelled because it got no hosted runner. Only package was rerun by hand (attempt 2). Master moved to 73bb5e6f, one Swift commit with no file in common. Passed on the merged tree 56a64f55: swift format lint, portable build and tests on athena (3768 tests, 2 skipped, 0 failures), Mac typecheck-tests, Mac release bundle, docs-check, check-scripts. Not done: a green package job, landing, exact-SHA macOS CI.

[2026-12-22T16:33:53Z · bob-cli-12d.1.4--4] PROGRESS: the macOS gate is green. Scripts/macos-ci-check exited 0 on CI run 51065017264, tested SHA 7a24a768, whose tree 90bfa4c7 is the a mark on 16cfba19: test (1/2), test (2/2), package and check all passed. The change was fast-forwarded onto master 73bb5e6f; the combined tree 56a64f55 is the one that already passed every local check in note 4. It is declared for landing through /sase_final. Not done: green macOS CI for the landed commit, scratch cleanup. Master CI for 73bb5e6f is red only because two jobs got no hosted runner.

[2026-12-22T18:12:45Z · bob-cli-12d.1.4--5] PROGRESS: the a mark landed on bob-mac-capture master as 96bdece6 (tree 56a64f55, the
tree that passed every local check in note 4). Its macOS CI run 51111239483 is not
finished: on attempt 1 test (2/2) and package got no hosted runner; attempt 2 was
running package with both test shards queued at 18:12 UTC. The first landed watch exited
2 with "gh is not authenticated", although gh is logged in and the run was still going.
Master is now 5165cc58, one docs-only commit on top, whose run 51123375020 has test
(1/2) green and two jobs queued. A new watch polls both runs, survives API errors and
lets Scripts/macos-ci-check --landed give the verdict. Not done: green macOS CI for the
landed commit, scratch cleanup.

PROPOSED FOLLOW-UP: Scripts/macos-ci-check in bob-mac-capture stops for good when GitHub
rate-limits the API. classify_gh_error lists "http 403" in AUTH_MARKERS, so a rate-limit
403 is reported as "gh is not authenticated" and never retried. It ended two of this
phase's checks early (notes 4 and 6). Treat a 403 that mentions a rate limit as
transient, wait for the reset, and say so in the log. Also, --landed refuses to rerun a
job that got no runner once master has moved on.

[2026-12-22T23:41:24Z · bob-cli-12d.1.4--6] PROGRESS: still waiting for macOS runners; no job has failed on the code. Landed run 51111239483 (96bdece6): package and test (1/2) passed; test (2/2) got no hosted runner on attempts 1 to 4 and was rerun alone as attempt 5 at 23:39 UTC. GitHub's annotation on the missed job says "Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times." Two later master commits contain the a mark: e1c70167 (run 51136353851) has both test shards and check green with package queued, and 97399d02 (run 51172007094) has test (1/2) green with two jobs queued. The new watch follows all three and accepts the first full pass, confirmed by Scripts/macos-ci-check --landed. Not done: green macOS CI for a landed commit, scratch cleanup.

[2026-12-23T00:14:28Z · bob-cli-12d.1.4--7] DONE: the a mark is on bob-mac-capture master as 96bdece6, and macOS CI is green for a master commit that contains it: e1c70167, run 51136353851 attempt 2, with test (1/2), test (2/2), package and check all passed. Scripts/macos-ci-check --landed confirmed that run directly (exit 0), not by a file match. The landed commit's own run 51111239483 passed package and test (1/2); its test (2/2) was still queued for a hosted macOS runner when this closed, and no job has failed on the code. Scratch refs and the scratch copies on athena and apollo are deleted.

Follow-up from note 6: ce274e64 (bob-cli-13b.2) fixed the rate-limit half.
PROPOSED FOLLOW-UP: the other half remains. Scripts/macos-ci-check --landed still refuses to rerun a job that got no hosted runner once master has moved past the commit (Follow.retry returns "master no longer points at <sha>").

## Dependencies

- **Depends on:** [bob-cli-129.1.3](../bob-cli-129/bob-cli-129.1.3.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [bob-cli-12d.1.1](bob-cli-12d.1.1.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-12d.1.5](bob-cli-12d.1.5.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-12d.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-12d.1.4.md) | [bob-cli-12d.1.4](bob-cli-12d.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@96bdece`](https://github.com/bobs-org/bob-mac-capture/commit/96bdece6e697ba3c8453f405fdc05bee33efbf87) | feat(agenda): show tasks whose agents need you beside the walk marks | [bob-cli-12d.1.4](bob-cli-12d.1.4.md) | 2026-12-22 11:34:50 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-129.1.4][1] | Check which walk notes and docs the concurrent agent-walk epic owns before editing Today Walk and Walker Footer | 1 |
| read-by | [agent:bob-cli-12d.1.4--4][2] | Check phase scope and notes before landing the a mark | 1 |
| read-by | [agent:bob-cli-12d.1.5][3] | Learn what landed before phase 5 reconciliation | 1 |
| read-by | [agent:research.bob-cli-13a.cld][4] | Timeline of Mac CI waits | 1 |
| read-by | [agent:research.bob-cli-13a.gem][5] | Investigate macOS CI waiting times for bob-cli-13a | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-129.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-12d.1.4.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-12d.1.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.bob-cli-13a.cld/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.bob-cli-13a.gem/README.md

<!-- sase:referenced-by:end -->
