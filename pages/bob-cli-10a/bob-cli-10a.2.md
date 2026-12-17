# Bead: bob-cli-10a.2 — Render-time link ladder for vault paths and plain-text fallbacks

[Bead Pages](../README.md) / [bob-cli-10a](README.md) / bob-cli-10a.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9j.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9j.plan.md) · **Assignee:** `bob-cli-10a.2` · **Size:** medium
**Created:** 2026-12-16 16:03:06 EST · **Closed:** 2026-12-16 17:38:45 EST
**Plan:** [202612/ref\_pdf\_local\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_pdf_local_links.md)

## Description

ladder: collect, resolve-in-Rust, and swap local links before code_catalog (rungs 0-3 and 6), with the opt-out, files: line, warnings, dry-run, code.json files/source.repo, docs, and fixtures.

## Notes

[2026-12-16T22:38:26Z · bob-cli-10a.2] PROPOSED FOLLOW-UP: just docs-check fails on published URL https://bobs-org.github.io/reference/json-capture/ identically on the clean base tree (bob-cli-104.8 split json-outputs; this tree has no json-capture page)

[2026-12-16T22:38:45Z · bob-cli-10a.2] Ladder rungs 0-3 and 6: collect/resolve/swap before code_catalog with image_links=file_open, opt-out, files: line, warnings, dry-run, additive code.json files[] and source.repo, docs, incident+hostile fixtures. cargo fmt --check passed; cargo clippy --workspace --all-targets --all-features (just lint flags, --jobs 1) passed; 14 local_links tests plus files_array catalog test passed earlier this run; epic-symbols none. just docs-check json-capture published-URL failure recorded as PROPOSED FOLLOW-UP (reproduced on clean base; bob-cli-104.8).

## Dependencies

- **Blocks:** [bob-cli-10a.3](bob-cli-10a.3.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10a.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.2.md) | [bob-cli-10a.2](bob-cli-10a.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`20636e2`](https://github.com/bobs-org/bob-cli/commit/20636e2c9837cb31d1111e31d2d4151246481a96) | feat(highlights): land local file links in bob-rendered PDFs | [bob-cli-10a.2](bob-cli-10a.2.md) | 2026-12-16 19:39:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10a.2--2][1] | Confirm bead completeness before host commit and close | 1 |
| read-by | [agent:bob-cli-10a.7.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-10a.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.7.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.land.md

<!-- sase:referenced-by:end -->
