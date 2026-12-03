# Bead: bob-cli-tt.1 — Shared callout engine on the generic Markdown route

[Bead Pages](../README.md) / [bob-cli-tt](README.md) / bob-cli-tt.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jj](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jj.md) · **Assignee:** `bob-cli-tt.1` · **Size:** medium
**Created:** 2026-12-03 11:32:05 EST · **Closed:** 2026-12-03 12:44:13 EST
**Plan:** [202612/pdf\_callouts.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/pdf_callouts.md)

## Description

engine: add the callouts module (Lua filter, TeX header, header-line separation), wire it into the generic and `-M` render paths and the saved-source catalog pass, with tests, gallery review, and docs.

## Notes

[2026-12-03T17:44:03Z · bob-cli-tt.1] PROPOSED FOLLOW-UP: just all lint fails on clean tree in unrelated files (capture/pomodoro_close.rs collapsible-if, capture_language/clip_placement.rs collapsible-if) — pre-existing, blocks gate

[2026-12-03T17:44:13Z · bob-cli-tt.1] Engine done: callouts module (Lua filter, TeX header, separate_callout_headers) wired as first Lua filter + header-includes on generic/-M route, frozen projection keeps source.md original, catalog projection for markdown/plain_note/attached, footnotehyper+framed declared. Tests: 20 callout unit/filter tests pass, full-render gallery (every kind, banner, nested, heading subhead, code+table, footnote at foot, image, 90-para long spans 6 pages, no [! leak) passes, highlights_ref 1287 pass, attach 12 pass. Gallery visually reviewed via pdftoppm (rule/tint/padding/title row/page breaks/nested). Mac best-effort: pandoc 3.11 filter ok, xelatex render ok, all TeX packages present. Docs: Callouts section, Prerequisites framed/footnotehyper, Output sentence, docs-gen+docs-check pass. just all lint fails pre-existing in unrelated files (recorded as follow-up).

## Dependencies

- **Blocks:** [bob-cli-tt.2](bob-cli-tt.2.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-tt.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tt.1/README.md) | [bob-cli-tt.1](bob-cli-tt.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4f48b76`](https://github.com/bobs-org/bob-cli/commit/4f48b76932c331843aa2e67c9da4bd3f79e20709) | feat(highlights): render GitHub callouts in ref PDF and HTML output | [bob-cli-tt.1](bob-cli-tt.1.md) | 2026-12-03 12:45:29 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tt.1][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tt.1/README.md

<!-- sase:referenced-by:end -->
