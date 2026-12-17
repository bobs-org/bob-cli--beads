# Bead: bob-cli-10a.7.1 — bob-ref protocol handler honors its contract (bob-plugins)

[Bead Pages](../README.md) / [bob-cli-10a.7](bob-cli-10a.7.md) / bob-cli-10a.7.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-10a.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.land.md) · **Assignee:** `bob-cli-10a.7.1` · **Size:** medium
**Created:** 2026-12-17 00:36:39 EST · **Closed:** 2026-12-17 01:07:15 EST
**Plan:** [202612/ref\_pdf\_links\_finish.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_pdf_links_finish.md)

## Description

bob-ref-handler: rewrite openBobRefUri to resolve src through source_markdown, validate params, pass page through, and open the note when there is no PDF. Fix the two protocol-registration tests, add handler tests and docs/bob-ref-uri.md, then build, test, and sync.

## Notes

[2026-12-17T06:06:43Z · bob-cli-10a.7.1] PROPOSED FOLLOW-UP: Remove tracked bob-emoji vault plugin files from vault Git and add the plugin directory to the vault .gitignore — surfaced by bob plugins sync; Bob does not untrack deployed files automatically.

[2026-12-17T06:07:15Z · bob-cli-10a.7.1] Implemented the bob-ref handler contract and docs, updated protocol registration coverage, and added handler tests. Verified npm run build; npm test (12,787 passed, 7 skipped, 53 perf passed); npm run docs:check (all gates passed, 449 docs tests passed and 1 skipped); focused URI tests (70 passed); and bob plugins sync. Plugin commit: 334b6dde. Recorded the unrelated bob-emoji vault Git warning as a proposed follow-up.

## Dependencies

- **Blocks:** [bob-cli-10a.7.4](bob-cli-10a.7.4.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10a.7.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.7.1/README.md) | [bob-cli-10a.7.1](bob-cli-10a.7.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@334b6dd`](https://github.com/bobs-org/bob-plugins/commit/334b6dde1e11867c1bd48d09a1a0fc36a13972ae) | fix(navigation): honor bob-ref URI contract | [bob-cli-10a.7.1](bob-cli-10a.7.1.md) | 2026-12-17 01:05:31 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10a.7.1][1] | Need the phase scope, prior notes, and design file before continuing assigned work | 2 |
| read-by | [agent:bob-cli-10a.7.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.7.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.7.land.md

<!-- sase:referenced-by:end -->
