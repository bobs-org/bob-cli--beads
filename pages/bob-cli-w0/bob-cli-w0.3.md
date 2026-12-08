# Bead: bob-cli-w0.3 — Browserless catalog ladder, chapters, and cover

[Bead Pages](../README.md) / [bob-cli-w0](README.md) / bob-cli-w0.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8k.plan.md) · **Assignee:** `bob-cli-w0.3` · **Size:** medium
**Created:** 2026-12-08 11:49:59 EST · **Closed:** 2026-12-08 14:57:01 EST
**Plan:** [202612/audible\_books\_route.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/audible_books_route.md)

## Description

audible_metadata: fetch book metadata from the public catalog API, with product-page JSON-LD as the fallback (fail closed). Refuse series and podcasts. Attach first-party chapters fail-open behind highlights.audible.chapters, and download the cover. Everything is fixture-tested through fake curl.

## Notes

[2026-12-08T19:57:01Z · bob-cli-w0.3] audible_metadata landed: audiobook/{mod,metadata,chapters} ladder (catalog API Tier 1 with stub detection, product-page JSON-LD Tier 2 fail-closed, series/podcast refusals, fail-open chapters with roles/counts, cover via podcast fetcher, highlights.audible.chapters auto|off), 7 trimmed live fixtures + FakeAudible + 16 unit tests + audible_fake CLI helper for the route phase, docs ladder + config row (trimmed page to 5981 words). Verified: cargo fmt clean, workspace clippy clean, 16/16 audiobook + config tests green, 9224-test lib run with 0 failures, 3/3 CLI audible tests green, docs-check green. Dead-code allow on mod audiobook is for the route phase (w0.5) to remove; live smoke left to rollout.

## Dependencies

- **Depends on:** [bob-cli-w0.2](bob-cli-w0.2.md) ✓ · ⧖ 2026-12-08
- **Blocks:** [bob-cli-w0.5](bob-cli-w0.5.md) ✓ · ⧖ 2026-12-08
- **Blocks:** [bob-cli-w0.7](bob-cli-w0.7.md) ✓ · ⧖ 2026-12-08

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w0.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w0.3/README.md) | [bob-cli-w0.3](bob-cli-w0.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`191b8c4`](https://github.com/bobs-org/bob-cli/commit/191b8c49448c4058b4240e55596573de6846ff51) | feat(highlights): add Audible book metadata ladder, chapters, and cover | [bob-cli-w0.3](bob-cli-w0.3.md) | 2026-12-08 14:58:39 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w0.3][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w0.3/README.md

<!-- sase:referenced-by:end -->
