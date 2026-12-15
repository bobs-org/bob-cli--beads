# Bead: bob-cli-ws — Lone @notebook header parses as an empty task list and reports notebook\_holds\_no\_tasks

[Bead Pages](../README.md) / bob-cli-ws

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-we.land` · **Size:** medium
**Created:** 2026-12-10 13:35:26 EST · **Closed:** 2026-12-12 13:25:10 EST

## Description

\## Bug

- **Location:** `src/native/capture_language/notebook.rs (notebook_task_route_error on an empty list header); exception in src/native/capture_complete/auto_apply.rs awaits_first_notebook_note`

On master 2687e202 with the installed bob:

    bob capture-parse -f json -- '@python'

This returns item mode `notebook_note`, `needs: []`, `list: {kind: "tasks", route: "python", count: 0}`, and a top-level diagnostic `notebook_holds_no_tasks`. Compare `bob capture-parse -f json -- '@python note'`, which is clean. Reproduced on base 983b5134 by bob-cli-we.4 and again by the bob-cli-we land agent. The cause is probably the editor parse treating a bodyless `@<notebook>` item as an empty task-list header and running the task-route check (`notebook_task_route_error`, src/native/capture_language/notebook.rs) on it. It should report the destination's benign next step (a `notebook_note` need, as `capture-complete` treats it) instead of an error.


Bob Mac Capture shows an error diagnostic right after you accept a notebook row (`@2py` auto-expanding to `@python`, or picking `python` from the `@` menu), before you have typed the note. The route-scope destination proof in src/native/capture_complete/auto_apply.rs works around this with `awaits_first_notebook_note`, which treats that diagnostic on a lone, empty, zero-count header as "awaiting its note". Once the parser reports a need instead, delete that exception and keep the route-scope tests green (`cargo test route_scope`, tests/cli/capture/route_scopes.rs). Proposed by bob-cli-we.4 note #2 and triaged by the bob-cli-we land agent.

## Notes

[2026-12-12T18:25:10Z · bob-cli-x9.4] Fixed by bob-cli-x9.4. Before (9a68035d): capture-parse on "@python" returned needs [], no spans, and notebook_holds_no_tasks; the new tests failed on that tree. After: mode notebook_note, needs ["notebook_note"], the notebook route span, the same list metadata, no diagnostic, also with a trailing newline or an empty "- " bullet. awaits_first_notebook_note is deleted and the route_scope tests pass without it. bob capture "@python" still refuses with notebook_holds_no_tasks and writes nothing. Checkbox, &, *, and merge forms are unchanged. Bob Mac Capture also needed a fix: its red text came from a dry run it started anyway, so it now treats notebook_note as a calm state and skips that run. just check passed; Scripts/macos-ci-check passed on the exact Mac tree (run 49006406328).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ws: Lone @notebook header parses as an empty task list and reports notebook_holds_no_tasks [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x9.5][1] | See how earlier phases of this epic closed their task beads | 1 |
| read-by | [agent:research.6i.cdx][2] | Compare candidate impact, known evidence, and scope for ranked bug research | 2 |
| read-by | [agent:research.6i.final][3] | Lead researcher: verify status/size of candidate beads for consolidated bug-fix ranking | 2 |
| read-by | [agent:research.6i.grk][4] | Verify highest-impact product-bug task beads against current code | 1 |
| read-by | [agent:research.6i.mus][5] | Review task beads to identify real bugs for ranked epic list | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.final/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.mus/README.md

<!-- sase:referenced-by:end -->
