# Bead: bob-cli-va.3 — Teach the Track Card model to classify and de-number numbered headings

[Bead Pages](../README.md) / [bob-cli-va](README.md) / bob-cli-va.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.86.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.86.plan.md) · **Assignee:** `bob-cli-va.3` · **Size:** medium
**Created:** 2026-12-06 16:18:37 EST · **Closed:** 2026-12-06 21:04:51 EST
**Plan:** [202612/track\_section\_numbering.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_section_numbering.md)

## Description

plugin-numbered-headings: in bob-plugins, add the strict section/record/body classifier and the de-number helper, fix jump fragments, Edit Guard labels, member rows, and managed keys, and keep bob-articles off track pages.

## Notes

[2026-12-06T22:34:11Z · bob-cli-va.3--2] PROPOSED FOLLOW-UP: Stabilize bob-plugins npm performance gates — the expanded editor workload failed at 53.58 ms/op on clean base f99fe6f1 and 53.36 ms/op on phase 9dfe01d1 against 47.5 ms/op; the 8,000-file tree index failed at 35.31 and 35.59 ms CPU respectively against 30 ms under comparable high load. Both same threshold failures reproduce on the parent baseline, so this phase did not introduce them. Existing task bob-cli-um tracks the editor-performance family; bob-cli-uk.8 #1 already proposed the tree-index follow-up.

[2026-12-07T02:04:51Z · bob-cli-va.3] Code landed earlier as bob-plugins 9dfe01d1 (feat(track-card): support gated numbered headings): section_numbers page gate + managed key, strict section/record/body classifier, trackCardDenumber with escape recovery, de-numbered jump fragments/Edit Guard labels/member rows (title+number)/Records cabinet, read-only Schema Card numbered bit, bob-articles stays off track pages, unit + track UI e2e tests, docs/track-card.md. Remaining deploy now done: the vault held an uncommitted bob-ledger-tools build (bob-cli_13, base f99fe6f) whose gap-claim work landed rebased as 62be6526 (bob-cli-v3.5); a 3-way merge of that build's 612-line main.js delta into HEAD reproduced HEAD exactly (CSS unchanged), so per docs/develop/deployment.md (deployed bytes in no commit, clean commit contains their work) ran bob plugins sync --repo <linked> --no-pull -p bob-ledger-tools -F from clean HEAD 2570b7ec == origin/master. Stamp now 2570b7ec clean; backups in ~/.local/state/bob-cli/plugin-backups/20261206-210432; full dry-run sync 0 to copy, no refusals. At HEAD: npm ci, build:check, and track-card, track-card-ux, bob-articles, note-card-species, album-header test scripts all pass. No epic symbols.

## Dependencies

- **Blocks:** [bob-cli-va.4](bob-cli-va.4.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-va.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-va.3.md) | [bob-cli-va.3](bob-cli-va.3.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`62d4efb`](https://github.com/bobs-org/bob-cli/commit/62d4efb59b39b8dacafbe029a89500d1eaba2e50) | docs(memory): define numbered album heading semantics | [bob-cli-va.3](bob-cli-va.3.md) | 2026-12-06 16:58:24 EST |
| bob-plugins | [`bob-plugins@9dfe01d`](https://github.com/bobs-org/bob-plugins/commit/9dfe01d1e11725987392bd503905fd6231980ff8) | feat(track-card): support gated numbered headings | [bob-cli-va.3](bob-cli-va.3.md) | 2026-12-06 16:59:10 EST |
| bob-cli | [`fba71ef`](https://github.com/bobs-org/bob-cli/commit/fba71ef9bf6e4844e54b7b081a022dd779d7e062) | docs(reference): regenerate numbered track glossary | [bob-cli-va.3](bob-cli-va.3.md) | 2026-12-06 17:18:00 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-va.3--1][1] | Need the active phase scope, prior notes, and verification requirements | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-va.3.md

<!-- sase:referenced-by:end -->
