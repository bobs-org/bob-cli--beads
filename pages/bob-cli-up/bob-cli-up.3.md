# Bead: bob-cli-up.3 — Described print: styled ledes, Contents abstracts and rule, and the Key

[Bead Pages](../README.md) / [bob-cli-up](README.md) / bob-cli-up.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.hu](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.hu.md) · **Assignee:** `bob-cli-up.3` · **Size:** medium
**Created:** 2026-12-05 18:29:40 EST · **Closed:** 2026-12-05 23:12:18 EST
**Plan:** [202612/printed\_outlines.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/printed_outlines.md)

## Description

described_print: give group ledes their own quiet style, print the group field's rule above Contents and each described section's abstract inside it (per contents_abstracts), and add the Key, which defines every described chip a reader will meet. Album and record editions only. Undescribed editions keep today's projected bytes.

## Notes

[2026-12-06T01:46:18Z · bob-cli-up.3] check notes -r

[2026-12-06T04:12:18Z · bob-cli-up.3] described_print done and verified. Group ledes now print as [desc]{.bob-lede} (serif italic muted); group field rule prints as [.bob-contents-rule] opening Contents; described sections print [.bob-contents-lede] abstracts after their Contents link (commonmark lazy-continuation shape handled); Key prints as ::: {.bob-key} with per-field ::: {.bob-key-field label rule} entries in schema order and chip+description rows. Selection: album excludes group field, record includes it; entries need a rule or a used described value; rows are used described values in outline pre-order with card crumbs. Undescribed editions byte-identical (all existing goldens pass). Tests: 4 new projection tests (rule/abstracts/Key, record group Key, nested abstracts at depth, hostile-text inertness), updated lede test, pandoc-gated TeX test for all new wrappers, return-links nav test. Suites: 1347 highlights_ref lib + 670 CLI highlights + 28 return-links pass; fmt/lint/docs-check clean. Proof: real renders on scratch vault /tmp/described-proof (album 2pp with rule+abstracts+Key, record 1pp with Section+Status Key) via pandoc 3.1.11.1. Two supporting fixes: return-links is_nav_list is abstract-aware (else group links gained return pills and Contents lost groups), and record anchors now emit hypertarget (pre-existing .1 defect: phantomsection/label never yields a rec-* dest, so record coverage always failed on real renders; .1's own dest test now passes). Env notes: installed footnotehyper.sty via tlmgr (was skipping gated tests); tall_callouts test still fails here — no pdftotext on apollo, unrelated. No epic-symbol leftovers.

## Dependencies

- **Depends on:** [bob-cli-up.2](bob-cli-up.2.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-up.4](bob-cli-up.4.md) ✓ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-up.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-up.3/README.md) | [bob-cli-up.3](bob-cli-up.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`911d146`](https://github.com/bobs-org/bob-cli/commit/911d146bd87523fd0eced8e0a1b4ca2fb35afa95) | feat(highlights): described print editions for album and record notes | [bob-cli-up.3](bob-cli-up.3.md) | 2026-12-05 23:13:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-up.3][1] | check phase notes and remaining work | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-up.3/README.md

<!-- sase:referenced-by:end -->
