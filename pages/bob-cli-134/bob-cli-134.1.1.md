# Bead: bob-cli-134.1.1 — In-draft rows for the (( completion context

[Bead Pages](../README.md) / [bob-cli-134.1](bob-cli-134.1.md) / bob-cli-134.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-134--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-134.md) · **Assignee:** `bob-cli-134.1.1` · **Size:** medium
**Created:** 2026-12-22 12:12:28 EST · **Closed:** 2026-12-22 13:43:17 EST
**Plan:** [202612/draft\_task\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/draft_task_links.md)

## Description

draft-link-rows: make bob capture-complete --draft-candidates prepend the draft's own new tasks to the wikilink_task context, each inserting a proven plain block link, with an oracle test, docs, and before/after bench numbers.

## Notes

[2026-12-22T18:42:52Z · bob-cli-134.1.1] PROPOSED FOLLOW-UP: capture saves two blocks with one ID when a sub-bullet repeats a new task ID — `A thing @home^buy`, blank line, `B thing @home` with child `- note ^buy` captures with ok:true and no warning, leaving two ^buy blocks in home.md, so [[home#^buy]] is ambiguous. Reproduces on base 5d634999. The new (( rows already refuse to link such a task; capture itself does not check.

[2026-12-22T18:43:01Z · bob-cli-134.1.1] PROPOSED FOLLOW-UP: a new project cannot take over a task when a nested note shares its name — with old/home_trip.md in the vault, `Call bank @home^call`, blank line, `Trip @home^trip@` with child `- ^call` is refused with: note "home_trip" is ambiguous: home_trip.md old/home_trip.md. The same project without the move bullet saves. Reproduces on base 5d634999.

[2026-12-22T18:43:11Z · bob-cli-134.1.1] PROPOSED FOLLOW-UP: draft picker rows show template mask text — in `Trip {0} @home^trip-{0}@ %t` with task bullets, the in_draft rows of the &, *, ~ and ~~ pickers report route home_trip_xxx, because completion runs on the masked draft. The disabled (( rows share the masked text and route but omit link_target. Cosmetic; reproduces on base 5d634999.

[2026-12-22T18:43:17Z · bob-cli-134.1.1] capture-complete -D now prepends this draft's new tasks to the (( picker as proven plain block links. Verified on the final tree: 10,806 library, 5,406 CLI and 989 other tests pass, plus just lint, fmt, docs-check and doctests. The oracle test captures every enabled pick on a fresh vault and resolves the saved link to the exact task. 300 flagless, closed-scope, prose and relationship-picker requests are byte-identical to base 5d634999. Bench, 2,345-note vault, 40 runs, p95 before/after: bare (( 129.6/127.9 ms, -O 107.1/111.5 ms, four-task draft -D 141.4/124.4 ms, -D -O 105.8/113.6 ms; stock lanes 124.3/133.6 and 108.8/104.3 ms. Flagless payloads unchanged; -D adds 1,337 bytes for 3 rows. One discovery per request, asserted. No epic symbols left.

## Dependencies

- **Blocks:** [bob-cli-134.1.3](bob-cli-134.1.3.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-134.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-134.1.1/README.md) | [bob-cli-134.1.1](bob-cli-134.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`453140b`](https://github.com/bobs-org/bob-cli/commit/453140b9c7aa4a6c9079a00c4f127ee425061445) | feat(capture): list the draft's own new tasks in the (( picker | [bob-cli-134.1.1](bob-cli-134.1.1.md) | 2026-12-22 13:44:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-134.1.1][1] | Check status and notes before closing the phase | 2 |
| read-by | [agent:bob-cli-134.1.2][2] | Need what phase 1 landed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-134.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-134.1.2/README.md

<!-- sase:referenced-by:end -->
