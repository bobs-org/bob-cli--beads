# Bead: bob-cli-wa.5.1 — Book overwrite promotion and chapter reconciliation

[Bead Pages](../README.md) / [bob-cli-wa.5](bob-cli-wa.5.md) / bob-cli-wa.5.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wa.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.5.md) · **Assignee:** `bob-cli-wa.5.1.land`
**Created:** 2026-12-09 19:18:35 EST
**Plan:** [202612/book\_overwrite\_promotion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/book_overwrite_promotion.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/book_overwrite_promotion.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/book_overwrite_promotion.md

<!-- sase:links:end -->

## Description

Complete bob-cli-wa.5 with atomic classic-book promotion, complete task-link repair, safe chapter reconciliation, and faithful read-only overwrite previews.

## Notes

[2026-12-10T06:28:19Z · bob-cli-wa.5.1.land] LANDING AUDIT AND FOLLOW-UP TRIAGE: Read this epic (no prior notes), every note on closed phases bob-cli-wa.5.1.1-.4, plan:202612/book_overwrite_promotion.md, parent plan and phase bob-cli-wa.5, all cited governing decisions, the actual overlay/executor/routes/catalog code and acceptance tests, and the epic commit history (6be7856c, 67ca1eaf, 23c4d7f3, 7b19081e, 4aeec603). Fetched origin/master; no commits beyond HEAD 4aeec603. Later sibling commits reviewed: rename/reparent 054ed7cc, state/today fc1d5a4c, catalog/store fixes 28db1ef7/e425353f/6e4bbc85/58c0a119, ownership/retry/archive fixes 4962489f/3a43f48a/b3cfd623; retain these integrations. Other later commits are capture grammar/docs, with no new overwrite consumer. Implemented foundations and existing recovery/17-unit Audible tests are present, but source audit finds remaining epic work: splice_chapter_blocks removes nonchapter content between chapters; untouched classification ignores authored type values/tags; link protection misses supported .md/relative forms and authored same-note/ref-note consumers; promotion does not map notes/drawers/requirements to project anatomy; reconciliation does not plan explicit owner status/title changes; initial-to-locked comparison omits overlay equality; per-file rewrite previews report the source owner path instead of consumer paths and label protected/read-only inputs as writes; locator-only diffs and Markdown preview/final source parity need completion. Empty-to-chapter replacement also needs settled #hide/grouping acceptance. These belong to the epic, not follow-up tasks. A medium tale in sase_plan_book_overwrite_landing_repairs.md will finish only these gaps, run focused tests plus just check/docs-check, and close this epic and parent phase bob-cli-wa.5 in the coder turn. No just check or check-full run in this audit; findings are static code evidence, not claimed new passing tests. epic-symbols for this epic and bob-cli-wa.5 both report none; current justfile has no fix/symvision recipe. FOLLOW-UP OUTCOMES: every child note reviewed; zero PROPOSED FOLLOW-UP entries, hence none accepted or declined from phases. One separate lander discovery predates this child: the birth renderer lacks the parent plan's explicit first-chapter fresh stamp. Used /sase_new_task, searched bug/all-type tasks and swept the last week, reviewed active epics; no duplicate. Recorded DISCOVERED ISSUE on causally owning active epic bob-cli-wa with source snapshot file:explicit:3541d1be3e355fe9b5c4e6bf and attribution to birth phase bob-cli-wa.2/child bob-cli-wa.2.1; no standalone task. This child remains open pending its repair tale; do not force-close it.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wa.5.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.5.1.land/README.md) | [bob-cli-wa.5.1](bob-cli-wa.5.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wa.5.1.1][1] | Need parent epic DECISIONS and prior phase remainder notes | 1 |
| read-by | [agent:bob-cli-wa.5.1.2--1][2] | Need the epic decisions and phase notes governing the assigned implementation | 1 |
| read-by | [agent:bob-cli-wa.5.1.3][3] | Need parent epic scope | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.5.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.5.1.2.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.5.1.3/README.md

<!-- sase:referenced-by:end -->
