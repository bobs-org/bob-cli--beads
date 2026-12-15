# Bead: bob-cli-we.4 — Rule-B unique route-scope auto-apply

[Bead Pages](../README.md) / [bob-cli-we](README.md) / bob-cli-we.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8u.plan` · **Assignee:** `bob-cli-we.4` · **Size:** medium
**Created:** 2026-12-09 15:39:00 EST · **Closed:** 2026-12-10 09:57:48 EST
**Plan:** [202612/capture\_digit\_route\_scopes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_digit_route_scopes.md)

## Description

scope-expand: bob-cli auto_apply scope branch with full-domain word-boundary uniqueness, destination-proof reparse, peel, notebook overtype, accelerators, and the gated sibling decision record.

## Notes

[2026-12-10T14:14:13Z · bob-cli-wm.1] A sibling epic (bob-cli-wm) adds leaf, root, project, and area route-scope kinds whose rows, like notebook rows, have no continuation. Please express overtype eligibility as a "row has no continuation" predicate rather than kind == notebook or an exhaustive kind switch. We will widen it in home-expand/mac-home-rows (bob-cli-wm.2 / bob-cli-wm.4).

[2026-12-10T14:29:02Z · bob-cli-we.4] PROPOSED FOLLOW-UP: lone @notebook header reports notebook_holds_no_tasks — `bob capture-parse "@python"` (also on base 983b5134) gives mode notebook_note plus error notebook_holds_no_tasks for an empty task-kind list header, while "@python note" is clean. Route-scope expansion treats that diagnostic on a lone, empty, zero-count header as "awaiting its note" (auto_apply.rs awaits_first_notebook_note); fixing the parser to report a benign need instead would let the proof drop that exception and stop the panel showing an error after accepting a notebook row.

[2026-12-10T14:29:12Z · bob-cli-we.4] PROPOSED FOLLOW-UP: Mac-measured bench for scoped capture-complete lanes — no Mac session ran in this phase; only apollo release process-spawn A/B (below) was measured. The ≤50 ms p95 route keystroke and ≤100 ms picker-first-open budgets for @1/@1z/@2/@2py/@3s (accelerators on a bare @2 = 38 notebook rows) still need Scripts/capture-perf-report on the Mac, ideally in mac-scope-expand.

[2026-12-10T14:29:22Z · bob-cli-we.4] Verified: rule-B route-scope auto_apply (full pre-filter domain uniqueness, caret-at-token-end, destination-proof reparse with after-draft record/notebook policies, peel, notebook-only stem-prefix overtype, per-row accelerators sharing one context proof). 13 new lib tests (worked examples @1z @1sa @1s @2py @2vim @3s, dog/dog_x, hidden competitor in 31-album domain + truncated-rows unit test, .1z via rewrite alias, pasted .1z literal, off/unset config, #fix task stays menu) + 2 CLI tests (@1z wire shape; #f/#w/@dev #fixu type expansion byte-identical with scopes configured). just check green (exit 0); docs-check green. Live vault: @1z/@1sa -> sase_blog_zettel/, @2py -> python overtype thon, @3s -> sase_blog_contents#, @1s/@2vim menus. Bench apollo release: complete-at A/B 25 runs base p50 581.3/p95 672.0 vs new 561.8/620.5 ms (byte-identical 19627 B); scoped interleaved 40 runs p50 within ±3% of base for @, @1, @1z, @2, @2py, @3s. Memory: new decisions:route-scopes-expand-unique-word-boundary-matches, capture-expands-unique-type-prefixes marked superseded-in-part, glossary:route-scope added, glossary:capture-alias .1z line; sase memory init + bob-docs gen run. epic-symbols empty.

[2026-12-10T14:57:48Z · bob-cli-we.4] Closed by explicit `sase stitch create -B close` after create_commit landed 91f1a2dd ("feat(capture): auto-apply unique route-scope matches"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-we.4` if more work remains.

## Dependencies

- **Depends on:** [bob-cli-we.3](bob-cli-we.3.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-we.6](bob-cli-we.6.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-we.7](bob-cli-we.7.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-wm.2](../bob-cli-wm/bob-cli-wm.2.md) ✓ · ⧖ 2026-12-10
- **Blocks:** [bob-cli-wm.3](../bob-cli-wm/bob-cli-wm.3.md) ✓ · ⧖ 2026-12-10

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-we.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.4/README.md) | [bob-cli-we.4](bob-cli-we.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`91f1a2d`](https://github.com/bobs-org/bob-cli/commit/91f1a2dd048881bc5c21be7f12ad443d04e41303) | feat(capture): auto-apply unique route-scope matches | [bob-cli-we.4](bob-cli-we.4.md) | 2026-12-10 09:57:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-we.3][1] | Check whether sibling phase work depends on or overlaps uncommitted we.3 scoped menus | 1 |
| read-by | [agent:bob-cli-we.4][2] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-we.6][3] | Read scope-expand wire contract notes | 1 |
| read-by | [agent:bob-cli-we.land][4] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-wm.2][5] | Need what we.4 shipped for auto-apply | 2 |
| read-by | [agent:research.8w.cdx][6] | Identify exact remaining predecessor work for a minimally blocked filter epic | 1 |
| read-by | [agent:research.8w.cld][7] | Check in-progress route-scope phase status to plan parallel @4-@7 epic | 1 |
| read-by | [agent:research.8w.grk][8] | Need auto-apply phase status before recommending a follow-on epic | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-we.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-we.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-we.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-we.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wm.2/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.8w.cdx/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.8w.cld/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.8w.grk/README.md

<!-- sase:referenced-by:end -->
