# Bead: bob-cli-w4.2 — Numbered track sections from the Schema Card

[Bead Pages](../README.md) / [bob-cli-w4](README.md) / bob-cli-w4.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8q.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8q.plan.md) · **Assignee:** `bob-cli-w4.2` · **Size:** medium
**Created:** 2026-12-09 08:12:27 EST · **Closed:** 2026-12-09 09:14:32 EST
**Plan:** [202612/property\_card\_editor\_completeness.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/property_card_editor_completeness.md)

## Description

numbered-toggle: in bob-plugins, add the album_track_numbers_v1 gate, authored-presence model, an n toggle fragment, a field-stage checkbox, hints, tests, and docs in both repos.

## Notes

[2026-12-09T14:14:32Z · bob-cli-w4.2] Numbered toggle done and verified: 241u gains trackNumbersCapable plus numberedAuthored (absent/false/true apart) with signature cover; new 241yn fragment (after yk, before yl) adds schemaNumberedEligible, choice-resolves-to-field toggle with minimal field.set ops (unset-only to clear, set-only to number), toggle-numbered action, and browse n with walk-style guards; 242c field stage shows Number track sections only on capable Choices fields with title-order teaching note and exact stage diffs (authored false untouched stays silent); 241ycb hints (n number/unnumber) and All-actions (Number/Stop numbering track sections) cover fields and resolving choices, inert without capability. Read-only dry-run of section unnumber on sase_blog_zettel reports 15 stale rewrites, painted by the existing preview line (new test asserts 3 pages rewritten paints); no extra held-page line needed and status/anchor.md untouched. Docs: albums.md keyboard/stage/All-actions, records.md Schema Card primary with YAML fallback; npm run docs:check and just docs-check pass. Tests: new album-schema-numbered suite (14 pass) plus header presence test, registered in test:unit; full test:unit 11799 pass 0 fail, test:perf 48 pass; build and build:check pass; bob plugins sync deployed ledger-tools main.js from this checkout. No Cargo.toml/CHANGELOG edits.

## Dependencies

- **Depends on:** [bob-cli-w4.1](bob-cli-w4.1.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-w4.4](bob-cli-w4.4.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w4.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w4.2/README.md) | [bob-cli-w4.2](bob-cli-w4.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e19d7dc`](https://github.com/bobs-org/bob-cli/commit/e19d7dcb228b1b890f2e10e08025c8d2d40c95db) | docs(records): make Schema Card the primary route for numbered track sections | [bob-cli-w4.2](bob-cli-w4.2.md) | 2026-12-09 09:15:58 EST |
| bob-plugins | [`bob-plugins@0d01a73`](https://github.com/bobs-org/bob-plugins/commit/0d01a73872f355928191ef30a54914fb21b6fd09) | feat(ledger-tools): number and unnumber track sections from the Album Schema Card | [bob-cli-w4.2](bob-cli-w4.2.md) | 2026-12-09 09:16:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w4.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-w4.4][2] | Need close notes and phase-commit evidence for the coverage decision | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w4.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w4.4/README.md

<!-- sase:referenced-by:end -->
