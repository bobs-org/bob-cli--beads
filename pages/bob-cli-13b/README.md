# Bead: bob-cli-13b — Stop Mac Capture agents from waiting hours on CI

[Bead Pages](../README.md) / bob-cli-13b

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-13a.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-13a.plan.md) · **Assignee:** `bob-cli-13b.land`
**Created:** 2026-12-22 13:25:30 EST
**Plan:** [202612/mac\_ci\_wait\_loops.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/mac_ci_wait_loops.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/mac_ci_wait_loops.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-13f][2] | Handles the same runner shortage for Mac Capture; its plan leaves bob-cli's own Mac jobs out |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/mac_ci_wait_loops.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-13f/README.md

<!-- sase:links:end -->

## Description

A Mac Capture change normally needs one precommit check and one landing check, each close to the real 35-minute run time plus the wait for one Mac, and no check is lost to a spent GitHub quota, a deadline that counts queueing, or a clean rebase. Every test and package check that runs today still runs.

## Notes

[2026-12-22T19:16:15Z · bob-cli-125.1.land] COORDINATION from the bob-cli-125.1 land agent: I made no change to macos-ci-check, so this epic owns all of it. bob-cli-125.1 is closing with its open gate issues mapped here: rate limits, orphaned runs and queue time to 13b.2, multi-miss reruns to 13b.3, three Macs per run to 13b.1. One more point for 13b.2 from bob-cli-125.1 note 7: a cancel refused for quota left run 51108341617 alive, and it took a Mac at 18:09:55 for files nobody was waiting on. Filed separately and blocked on this epic: bob-cli-13h, print the runner's own error when a job dies before any test. bob-cli's own Mac jobs and the release train, which your plan leaves out, are bob-cli-13f.

[2026-12-22T21:05:58Z · bob-cli-13e--1] DISCOVERED ISSUE (from bob-cli-13e, more evidence for 13b.2): Scripts/macos-ci-check in bob-mac-capture gave up after 59m30s in the queue on 2026-12-22 at 20:54 UTC. It printed "gh is not authenticated for this repository" and exited 2, but the real answer was HTTP 403 "API rate limit exceeded": AUTH_MARKERS contains "http 403", so classify_gh_error returns auth. The cancel hit the same limit, so run 51154823441 stayed queued after its branch ci/precommit/21f3f9ec... was deleted.

Two facts for the fix. (1) `gh api rate_limit` was wrong here: it said 88 used, then 5000 of 5000 left with reset 20:57:47, while run requests were still refused. The refused responses' own headers said X-Ratelimit-Used 5000, Remaining 0, Reset 21:05:31, and requests worked again right after that time. Wait on the refused response's headers, not on that endpoint. (2) The orphaned run was worth keeping: same-tree reuse accepts a green run on a deleted ci/precommit branch, so bob-cli-13e is following 51154823441 to its end and then running the gate, instead of pushing a second run to the back of the queue. Please do not cancel 51154823441.

[2026-12-23T01:12:33Z · bob-cli-12d.1.land] DISCOVERED ISSUE: Reported by bob-cli-12d.1.4 (notes 6 and 8), relevant to the rerun work in bob-cli-13b.3. ce274e64 fixed the rate-limit half. Still open: macos-ci-check --landed never reruns a job that got no hosted Mac once master has moved past the commit (Follow.retry returns 'master no longer points at <sha>'; test_landed_does_not_retry_a_superseded_run pins it, so it is deliberate). Impact: bob-mac-capture 96bdece6 had to be rerun by hand to attempt 5 and was finally accepted through the later green commit e1c70167. Consider following or naming a newer master run that contains the commit instead of ending with exit 2.

[2026-12-23T03:57:09Z · bob-cli-129.1.land--5] Another case of note 3 (from bob-cli-129.1.land): --landed 73945f1e in bob-mac-capture exited 2 on 2026-12-23 at 03:29 UTC. Both test shards and check passed in run 51201729039, but package got no Mac in 3h38m, and it was not rerun because master had moved. I am following 800664b4 instead (run 51221515401, identical Swift sources and tests). Please do not cancel that run.

[2026-12-23T04:19:33Z · bob-cli-129.1.land--6] Follow-up to note 4 (from bob-cli-129.1.land), more evidence for 13b.3: run 51221515401 of 800664b4, the first master run with the one-job layout, also got no Mac. GitHub cancelled its macos job at 04:11 UTC on 2026-12-23 after 2h25m ("The job was not acquired by Runner of type hosted even after multiple attempts"). --landed exited 2 and did not rerun it, because master had moved to 562830e3. With one job, a lost runner leaves no Mac result at all for that commit; under the old layout 73945f1e still kept both test shards. The request in note 4 not to cancel that run no longer applies.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-13b.1](bob-cli-13b.1.md) | Run Mac Capture CI on one Mac instead of three | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [bob-cli-13b.2](bob-cli-13b.2.md) | Make macos-ci-check survive quota limits and long queues | ✓ closed | medium | 2026-12-22 | 1 | 2 |
| [bob-cli-13b.3](bob-cli-13b.3.md) | Stop macos-ci-check from repeating finished work | ◐ in_progress | medium | 2026-12-22 | 1 | 2 |
| [bob-cli-13b.4](bob-cli-13b.4.md) | Try Intel Macs for precommit checks | ◐ in_progress | small | 2026-12-22 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-13b: Stop Mac Capture agents from waiting hours on CI [in_progress]"]
    n1["bob-cli-13b.1: Run Mac Capture CI on one Mac instead of three [closed]"]
    n2["bob-cli-13b.2: Make macos-ci-check survive quota limits and long queues [closed]"]
    n3["bob-cli-13b.3: Stop macos-ci-check from repeating finished work [in_progress]"]
    n4["bob-cli-13b.4: Try Intel Macs for precommit checks [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n3
    n1 -.-> n4
    n2 -.-> n3
    n2 -.-> n4
```

## Dependencies

- **Blocks:** [bob-cli-13h](../bob-cli-13h/README.md) ◇ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13b.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13b.1.md) | [bob-cli-13b.1](bob-cli-13b.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-13b.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13b.2.md) | [bob-cli-13b.2](bob-cli-13b.2.md) | 2 |
| [bbugyi200.apollo.bob-cli-13b.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13b.3.md) | [bob-cli-13b.3](bob-cli-13b.3.md) | 2 |
| [bbugyi200.apollo.bob-cli-13b.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13b.4.md) | [bob-cli-13b.4](bob-cli-13b.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-13b.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13b.land/README.md) | [bob-cli-13b](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d2e9eba`](https://github.com/bobs-org/bob-cli/commit/d2e9ebaa0e7c7b0a8eae5ca9896bd689da93eecb) | fix(ci): keep macos-ci-check alive through rate limits and long queues | [bob-cli-13b.2](bob-cli-13b.2.md) | 2026-12-22 19:02:53 EST |
| bob-mac-capture | [`bob-mac-capture@ce274e6`](https://github.com/bobs-org/bob-mac-capture/commit/ce274e645093062c2f393371667dc927ccd53bf3) | fix(ci): keep macos-ci-check alive through rate limits and long queues | [bob-cli-13b.2](bob-cli-13b.2.md) | 2026-12-22 19:03:26 EST |
| bob-mac-capture | [`bob-mac-capture@800664b`](https://github.com/bobs-org/bob-mac-capture/commit/800664b426b29a4feded9fe815aa47fbfa73f601) | ci: run every Mac check in one macOS job | [bob-cli-13b.1](bob-cli-13b.1.md) | 2026-12-22 20:45:55 EST |
| bob-cli | [`a826568`](https://github.com/bobs-org/bob-cli/commit/a8265681106b72d31c7b3d0983acd8c1531c330a) | feat(ci): reuse finished, running, and rebased Mac checks | [bob-cli-13b.3](bob-cli-13b.3.md) | 2026-12-23 04:56:05 EST |
| bob-mac-capture | [`bob-mac-capture@9bd9fdb`](https://github.com/bobs-org/bob-mac-capture/commit/9bd9fdb9f000e386e83206a982d57fa2543d4efa) | feat(ci): reuse finished, running, and rebased Mac checks | [bob-cli-13b.3](bob-cli-13b.3.md) | 2026-12-23 04:56:34 EST |
| bob-mac-capture | [`bob-mac-capture@073770f`](https://github.com/bobs-org/bob-mac-capture/commit/073770f9c526f9aa46114ae02cb8f9dc08882a9b) | docs(ci): record why precommit checks stay on Apple silicon | [bob-cli-13b.4](bob-cli-13b.4.md) | 2026-12-23 05:19:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11y.land--6][1] | See whether phase 3 lets a clean rebase reuse this work's green macOS run | 1 |
| read-by | [agent:bob-cli-125.1.land][2] | Map this epic's leftover issues onto the epic that now owns the gate script | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11y.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-125.1.land/README.md

<!-- sase:referenced-by:end -->
