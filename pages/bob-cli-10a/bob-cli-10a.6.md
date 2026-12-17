# Bead: bob-cli-10a.6 — Link audit row in bob ref doctor

[Bead Pages](../README.md) / [bob-cli-10a](README.md) / bob-cli-10a.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9j.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9j.plan.md) · **Assignee:** `bob-cli-10a.6` · **Size:** small
**Created:** 2026-12-16 16:03:08 EST · **Closed:** 2026-12-16 23:02:57 EST
**Plan:** [202612/ref\_pdf\_local\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_pdf_local_links.md)

## Description

audit: read-only pdf links doctor row classifying every bob-rendered reference PDF with the gate classifier, plus carried-copy drift warnings and docs.

## Notes

[2026-12-17T04:02:33Z · bob-cli-10a.6] PROPOSED FOLLOW-UP: just docs-check lint fails on clean base tree (docs/develop/plugins/plugin-apis.md 9942/8000 words, docs/reference/plugins/task-status-cycler.md 6044/6000) — pre-existing docs budget overruns unrelated to the audit phase; see bob-cli-105.11 docs budget follow-up

[2026-12-17T04:02:57Z · bob-cli-10a.6] Audit row landed: append_pdf_links_row classifies every bob-rendered reference PDF with the gate classifier (read-only), prints pdf links ok/warn with per-class breakdown (relative, file:line, GoToR, launch, missing, unknown scheme) plus top-10 worst warning, and carried files drift warning from files[] sha256. Per-host cache at ref-pdf-links.json keyed by path/size/mtime (never writes vault). Verified: cargo fmt clean, just lint passes, 6/6 doctor tests pass (dead classes, clean PDF, missing skip, carried mismatch+missing, file:line detection). docs/ref.md updated; after_help untouched (already omits library rows). just docs-check lint fails identically on clean base (pre-existing plugin doc budget overruns, recorded as PROPOSED FOLLOW-UP). decision_record=false so no memory write.

## Dependencies

- **Depends on:** [bob-cli-10a.3](bob-cli-10a.3.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10a.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.6/README.md) | [bob-cli-10a.6](bob-cli-10a.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`cf97d27`](https://github.com/bobs-org/bob-cli/commit/cf97d27573a7a905d59bd046afc2eb0fda10c6d9) | feat(highlights): add bob-rendered PDF link audit row to bob ref doctor | [bob-cli-10a.6](bob-cli-10a.6.md) | 2026-12-16 23:04:25 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10a.6][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-10a.7.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-10a.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.7.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.land.md

<!-- sase:referenced-by:end -->
