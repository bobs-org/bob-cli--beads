# Bead: bob-cli-ud.1 — bob-cli: item-start backslash types @

[Bead Pages](../README.md) / [bob-cli-ud](README.md) / bob-cli-ud.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jz](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jz.md) · **Assignee:** `bob-cli-ud.1` · **Size:** medium
**Created:** 2026-12-04 09:34:24 EST · **Closed:** 2026-12-04 10:07:44 EST
**Plan:** [202612/backslash\_item\_start\_route\_alias.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/backslash_item_start_route_alias.md)

## Description

bob_alias: add the `\` → `@` rewrite at an empty item start with alias id `route_item_start` and its tip, then update help, docs, the glossary strand, and tests, bench the rewrite lane, and land on bob-cli.

## Notes

[2026-12-04T15:07:44Z · bob-cli-ud.1] Landed item-start `\` → `@` as alias id route_item_start on bob capture-rewrite --cursor. expand_item_start_route_alias fires first on the `\` arm; expand_directive_alias still handles `Buy milk \` and `- \`. Literal: `\Buy milk`, `\#fix`, continuation-line `\`, `\\`, no-cursor, template drafts. `.` still `#`. capture-parse / paste / bob capture keep literal `\`. Restored capture-parse help to grammar 41 `/`/`//` plus `@route^id` task_goto. Docs + glossary:capture-alias only. Mac Capture is bob-cli-ud.2.

Verified: rewrite_draft_expands_item_start_backslash_route_alias, item_start_at_teaches_backslash_not_dot, every_alias_id_has_a_stamped_forward_fixture, the_tipped_classification_matches_the_v1_lessons, sigil_alias_tip_proves_each_positive_row, CLI rewrite JSON for `\`, later-item `\`, and `- \`; just fmt; just docs-check.

Athena A/B (HEAD e05de38a vs this tree, release bob, BOB_DIR=/home/bryan/bob, rewrite-alias draft `.`, parse-plain `buy milk`, 5 runs + 1 warmup, both binary orders). p50/p95 ms:

rewrite-alias order base→new: 5.506/5.874 → 5.362/5.759
rewrite-alias order new→base: 6.165/6.369 vs 5.852/6.039
parse-plain order base→new: 6.958/7.486 → 6.781/7.092
parse-plain order new→base: 7.450/12.455 (one 12.5 ms outlier) vs 7.596/8.007; rerun p50 ~7.0–7.6 both sides

Item-start `\` rewrite (python, 5 runs + 1 warmup): new p50 5.656 p95 5.861 vs base literal p50 5.194 p95 5.805. Under the 50 ms keystroke budget. No >20% p50 regression. Vault git status unchanged.

No leftover --epic-symbol entries. Did not close parent bob-cli-ud.

[2026-12-04T15:27:18Z · bob-cli-ud.1--1] Fixed leftover unit-test corpus after just check: rewrite_draft_leaves_backslash_goto_drafts_literal no longer expects a lone item-start \ to stay literal; sigil_alias_tip_stays_silent no longer includes @ and Buy milk\n\n@ (those teach \). Added both to the reverse-proof prefix list.

[2026-12-04T15:46:54Z · bob-cli-ud.1--2] just check failed again on known flake bob-cli-u1: filter_default_uppercase_and_acronym_titles received Folded/note from a concurrent callout test (ToolRun 9d8543299c646527b04ba26fd409d8dd). +1 on bob-cli-u1 with file:explicit:3f3e219d8d735058501a56d4. Isolated pandoc_latex_with_reader onto tempfile::tempdir() so parallel lib tests cannot share source.md. Capture corpus fix from note #2 is unchanged.

## Dependencies

- **Blocks:** [bob-cli-ud.2](bob-cli-ud.2.md) ✓ · ⧖ 2026-12-04

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-ud.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ud.1.md) | [bob-cli-ud.1](bob-cli-ud.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`76cb351`](https://github.com/bobs-org/bob-cli/commit/76cb351580c394290dad9087b3ccdd70151816bc) | feat(capture): type @ from an item-start backslash | [bob-cli-ud.1](bob-cli-ud.1.md) | 2026-12-04 11:17:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.68.cdx][1] | Check completed versus outstanding work before recommending supersession | 1 |
| read-by | [agent:research.68.cld][2] | Research: history and status of capture item-start alias epics | 1 |
| read-by | [agent:research.68.gem][3] | Inspect bob-cli-ud.1 phase details | 1 |
| read-by | [agent:research.68.grk][4] | Need epic scope, landed alias behavior, and open Mac phase before critiquing start-of-capture aliases | 1 |
| read-by | [agent:research.68.mus][5] | Research capture alias backslash/dot history; need phase context | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.68.cdx/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.68.cld/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.68.gem/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.68.grk/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.68.mus/README.md

<!-- sase:referenced-by:end -->
