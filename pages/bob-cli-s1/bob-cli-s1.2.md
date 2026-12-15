# Bead: bob-cli-s1.2 — Summaries through extract, inline, and adopt

[Bead Pages](../README.md) / [bob-cli-s1](README.md) / bob-cli-s1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.ge` · **Assignee:** `bob-cli-s1.2` · **Size:** medium
**Created:** 2026-11-29 11:53:05 EST · **Closed:** 2026-11-29 13:33:52 EST
**Plan:** [202611/prose\_summaries.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/prose_summaries.md)

## Description

cli-convert: lift section summaries into frontmatter on extract and lower them back on inline. Add `-S, --summary` to extract and adopt with the summary-required refusal, report the summary in ProseConversion, extend the round-trip tests, and update docs.

## Notes

[2026-11-29T18:33:52Z · bob-cli-s1.2--1] extract lifts section [!summary] into frontmatter, inline lowers it as a canonical callout, and extract/adopt -w refuse without a one-line summary. Verified this turn: cargo fmt --all -- --check, 89 native::prose tests, 59 CLI prose tests. Prior just check exited 0. No leftover --epic-symbol entries.

## Dependencies

- **Depends on:** [bob-cli-s1.1](bob-cli-s1.1.md) ✓ · ⧖ 2026-11-29
- **Blocks:** [bob-cli-s1.3](bob-cli-s1.3.md) ✓ · ⧖ 2026-11-29
- **Blocks:** [bob-cli-s1.6](bob-cli-s1.6.md) ✓ · ⧖ 2026-11-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-s1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s1.2.md) | [bob-cli-s1.2](bob-cli-s1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ba3abf8`](https://github.com/bobs-org/bob-cli/commit/ba3abf84dae1d1f3c58584da3fbacdf005f46ad3) | feat(prose)!: require summaries on extract and adopt writes | [bob-cli-s1.2](bob-cli-s1.2.md) | 2026-11-29 13:35:01 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s1.2--1][1] | Need current status after just check passed but host completion failed | 1 |
| read-by | [agent:bob-cli-s1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s1.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s1.land/README.md

<!-- sase:referenced-by:end -->
