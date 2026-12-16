# Bead: bob-cli-yz.5 — Tags expand as soon as one is unique

[Bead Pages](../README.md) / [bob-cli-yz](README.md) / bob-cli-yz.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6u.plan.md) · **Assignee:** `bob-cli-yz.5` · **Size:** medium
**Created:** 2026-12-15 09:46:47 EST · **Closed:** 2026-12-15 20:33:09 EST
**Plan:** [202612/percent\_o\_tag\_family.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/percent_o_tag_family.md)

## Description

tag-expansion: feat(capture). An additive auto_apply on the task_tag context, proved over the full catalog: claimed accelerator → unique full-name prefix → unique _/-// segment prefix. No trailing space, overtype absorption, and peel; reparse proves the edit. Bench, docs, and the optional decision record.

## Notes

[2026-12-16T01:32:50Z · bob-cli-yz.5] Landed for later phases (bob-cli-yz.7 Mac): task_tag rows now carry `accelerator` = claimed letter OR the shortest proving query, which can be multi-letter (seed catalog: agent "a", agent_plan "p", agent_research "r", off "of", hide "h"; on has none). Underline it where it begins: name start, else the first `_`/`-`/`/` segment that starts with it. Disabled rows carry no accelerator. `auto_apply` on task_tag: index, peel (token minus last char, e.g. "%o:of" -> "%o:o"), overtype = rest of the name after the matched prefix/segment (null when nothing is left or a claimed letter sits mid-word). No trailing space; exact names (`%o:on`, `%o:agent`) never propose. Bench (release, hyperfine p50 on fresh binary copies, before -> after): complete %o: 9.00 -> 8.64 ms, %o:a 9.14 -> 9.07, %o:p 9.07 -> 9.40, %o:o 8.23 -> 8.16, control #f 12.60 -> 12.11; bench_capture p50: complete-hash 21.4 -> 20.6, complete-eq 20.2 -> 19.7, complete-colon 171.0 -> 165.8, parse-typed 25.3 -> 25.3 ms (all noise; proposals add one in-memory reparse).

[2026-12-16T01:32:55Z · bob-cli-yz.5] PROPOSED FOLLOW-UP: flaky highlights_ref::queued_names::tests::one_stem_is_named_by_one_print_at_a_time — failed once (name_busy) in full `just test` on this tree, passed 3/3 alone; already recorded as a PROPOSED FOLLOW-UP on bob-cli-z1.1.

[2026-12-16T01:33:09Z · bob-cli-yz.5] task_tag auto_apply landed in capture_complete/auto_apply.rs (decorate_task_tag): full-catalog proof claimed accelerator -> unique name prefix -> unique _/-// segment (only when no name prefix), listed+enabled target, changed draft, non-exact query at token end, reparse keeps mode/adds no diagnostic/no task_tag need/names the target; no trailing space, peel = token minus last char, overtype = rest of name. Rows report accelerator as claimed letter or shortest proving query. Verified: 14 TAGS unit tests (keystroke table, accelerator beats shared prefix, segment and nested / matches, exact names stay a menu, hint drift fails safe, unlisted and disabled rows compete, overtype/peel, caret position, %o; typo), CLI complete_directives (auto_apply JSON, signed-agent rows), cargo fmt, just lint, just docs-gen + docs-check pass; just test 1 unrelated known flake (queued_names, passes alone). Bench within noise. Docs: docs/capture.md Tag expansion + reference/CLI help. Memory: decisions:task-tags-expand-unique-matches added; capture-expands-unique-type-prefixes marked superseded in part.

## Dependencies

- **Depends on:** [bob-cli-yz.3](bob-cli-yz.3.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [bob-cli-yz.4](bob-cli-yz.4.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-yz.7](bob-cli-yz.7.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-yz.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.5/README.md) | [bob-cli-yz.5](bob-cli-yz.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b995d3e`](https://github.com/bobs-org/bob-cli/commit/b995d3e1312034f8d868c9eb0e5b2cdde431467b) | feat(capture): expand %o: tags as soon as one is unique | [bob-cli-yz.5](bob-cli-yz.5.md) | 2026-12-15 20:34:17 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-yz.5][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.5/README.md

<!-- sase:referenced-by:end -->
