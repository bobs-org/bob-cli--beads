# Bead: bob-cli-y7.1 — Align planner and report contract (bob-cli)

[Bead Pages](../README.md) / [bob-cli-y7](README.md) / bob-cli-y7.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6q.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6q.plan.md) · **Assignee:** `bob-cli-y7.1` · **Size:** medium
**Created:** 2026-12-14 20:28:12 EST · **Closed:** 2026-12-14 21:30:05 EST
**Plan:** [202612/merge\_beats\_outline.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/merge_beats_outline.md)

## Description

align-model: add heading levels to PostOutline, a pure align planner beside match_sections, additive report fields (unmatched_headings, align pending and order drift, missing-section insert lines), and the shared heading-words fixture.

## Notes

[2026-12-15T02:29:44Z · bob-cli-y7.1] HANDOFF for align-cli: src/native/albums/prose_align.rs is the pure planner. align_album(declaration, members, post) -> AlignPlan {items, disclosures, unmatched, pending, order_drift}. AlignPlan::choose(&[(id, action)], &[(id, text)]) validates -a/-d (refusals align_action_unknown / align_action_conflict) and returns Chosen; AlignPlan::resolve(&Chosen).ops is the ordered envelope op list (removes, relabels, adds parents-first with flat declared positions, structure, then one prose.set with the full sections map and note "[[target]]"). choose/ItemKind::as_str/the item, disclosure, and refusal fields carry cfg_attr(not(test), allow(dead_code)) until the CLI reads them; drop those attributes when wiring. Item ids: h<line>, p:<key>, c:<key>, x:<key>, s:structure. Action names: add, skip, map:c:<key>, relabel:c:<key>, relabel, map, split, leave, preamble, remove, clean, reorder (s:structure takes skip|reorder per the reorder=yes decision). Report additions (no capability yet): sections[].heading.level (matched), sections[].heading.insert_line (missing), prose.unmatched_headings[{line,text,level,parent,depth,action,item}] where action is the owning item default (add|skip|relabel|clean), and prose.align{pending,order_drift}. docs/records.md still needs these keys (assigned to align-cli). Round-trip tests in prose_align/tests.rs already apply resolved ops through plan_update and re-align to zero pending with post bytes unchanged.

[2026-12-15T02:29:49Z · bob-cli-y7.1] PROPOSED FOLLOW-UP: choice.set mangles labels that start with a non-ASCII letter — albums/output.rs split_icon treats any non-ASCII-alphanumeric first char as an icon, so a parent-only or label-only choice.set (and its inverse) rewrites "Été" as "É té". Pre-existing in the bob albums update path (Schema Card reparent hits it too); Align relabels pass an explicit emoji to avoid it, but Align reorder parent-sets and every inverse still go through split_icon.

[2026-12-15T02:29:54Z · bob-cli-y7.1] PROPOSED FOLLOW-UP: heading_words drops underscores inside an unaliased wikilink ("See [[a_note]]" -> "see anote") because strip_inline_markup runs after replace_wikilinks and eats single "_" as emphasis. Pre-existing; recorded as-is in tests/fixtures/prose/heading_words.json so heading-parity copies the same behavior. Fixing it changes matching for any label/heading pair that relies on it, so it needs the fixture and the plugin updated together.

[2026-12-15T02:30:05Z · bob-cli-y7.1] align-model done. PostHeading gains level and its [!summary] text; PostOutline gains end_line. SectionMatch::Matched carries level and Missing carries insert_line (next matched heading in pre-order, else end of note). match_sections now exposes claims (first plus repeats). New pure src/native/albums/prose_align.rs: post-only add/deep skip by matched-level threshold, inferred parent/depth/sibling position, rename pairs (lone pair only), album-only leave/preamble/remove guards, stale/redundant exception clean (with label adoption), key collisions via normalize_stem, duplicate/ambiguous disclosures, opt-in s:structure reorder (reorder=yes) emitting choice.set parent + choice.move, and resolve() composing one envelope. Report adds heading level/insert_line, unmatched_headings, align{pending,order_drift}; no capability advertised. Shared fixture tests/fixtures/prose/heading_words.json (39 cases) asserted by a Rust test. Verified: 13 planner tests incl. two round trips through plan_update (re-align yields zero pending, post bytes unchanged), CLI albums_prose tests for the new keys and an unchanged held object, full just check exit 0 (53 test binaries green), just docs-check passed. No Cargo.toml/CHANGELOG edits.

## Dependencies

- **Blocks:** [bob-cli-y7.2](bob-cli-y7.2.md) ✓ · ⧖ 2026-12-14
- **Blocks:** [bob-cli-y7.3](bob-cli-y7.3.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y7.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.1/README.md) | [bob-cli-y7.1](bob-cli-y7.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`6cb7d2f`](https://github.com/bobs-org/bob-cli/commit/6cb7d2fbaefaa934adc18a23e4d6b03e14dd8caf) | feat(prose): plan album alignment against the post's headings | [bob-cli-y7.1](bob-cli-y7.1.md) | 2026-12-14 21:31:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y7.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-y7.2][2] | Check what align-model landed for align-cli to build on | 1 |
| read-by | [agent:bob-cli-y7.5][3] | Read handoff notes from prerequisite phases for merged outline | 1 |
| read-by | [agent:bob-cli-y7.6][4] | Need align-cli/align-model close notes for the bob prose align JSON contract | 1 |
| read-by | [agent:bob-cli-y7.land][5] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.6/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.land/README.md

<!-- sase:referenced-by:end -->
