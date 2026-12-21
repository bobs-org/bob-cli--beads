# Bead: bob-cli-11x.3 — Draft-local tokens, blank-line ^id, and draft diagnostics

[Bead Pages](../README.md) / [bob-cli-11x](README.md) / bob-cli-11x.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7f.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.7f.plan.md) · **Assignee:** `bob-cli-11x.3` · **Size:** medium
**Created:** 2026-12-21 08:39:35 EST · **Closed:** 2026-12-21 13:46:22 EST
**Plan:** [202612/same\_capture\_dependencies.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/same_capture_dependencies.md)

## Description

draft-grammar: lex &- / &^id (plus *, ~, ~~ forms), allow a trailing ^id on standalone tasks, and build the DraftTargetTable with every local_ref_* diagnostic and the cycle check. Add the capture-parse draft_ref JSON, bump grammar to 53, and keep capture execution fail-closed for now.

## Notes

[2026-12-21T18:45:50Z · bob-cli-11x.3] PROPOSED FOLLOW-UP: just docs-check stays red on generated gitignored plugins/bob-navigation-hotkeys.md at 6026 words vs the 6000 reference cap; it regenerates from untouched plugin sources with none of this phase text. Fix by trimming generated plugin docs or adjusting inventory, same class as pre-existing overruns noted on bob-cli-10a.6.

[2026-12-21T18:46:22Z · bob-cli-11x.3] draft-grammar complete. Verified: cargo fmt clean; just lint with repo gates clean; full workspace suite 16878 passed 0 failed (lib capture_language 1098 incl 31 new draft_refs unit tests; CLI capture::draft_refs 8/8). capture-parse reports grammar 53 with draft_ref/resolved_item/resolved_text/resolved_span plus draft_ref spans and every local_ref_* inline diagnostic; bob capture and --dry-run refuse draft refs pre-write with shared diagnostics and fail valid ones closed via local_ref_unsupported. Standalone trailing ^id names tasks under @route and inbox routing. Bench A/B debug binaries on parse-plain/parse-link: base p50 34.2/40.0ms vs after 34.8/37.9ms, no lane regression. just docs-check has one remaining error on generated gitignored plugins/bob-navigation-hotkeys.md at 6026/6000 words from untouched plugin sources, recorded as PROPOSED FOLLOW-UP; capture-syntax.md fits at 5999/6000 after moving the section to json-capture#draft-local-refs. decisions:same-capture-dependencies strand generated via docs-gen per authorization.

## Dependencies

- **Depends on:** [bob-cli-11x.1](bob-cli-11x.1.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-11x.4](bob-cli-11x.4.md) ◐ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-11x.5](bob-cli-11x.5.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11x.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.3/README.md) | [bob-cli-11x.3](bob-cli-11x.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`3a27186`](https://github.com/bobs-org/bob-cli/commit/3a27186673ec27e73a64b63aafb8eff03806a7af) | feat(capture): add draft-grammar refs with DraftRef targets and local\_ref diagnostics | [bob-cli-11x.3](bob-cli-11x.3.md) | 2026-12-21 14:18:59 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11x.3][1] | Check phase notes for bench evidence and remaining work | 10 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.3/README.md

<!-- sase:referenced-by:end -->
