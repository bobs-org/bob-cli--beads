# Bead: bob-cli-w0.3 — Browserless catalog ladder, chapters, and cover

[Bead Pages](../README.md) / [bob-cli-w0](README.md) / bob-cli-w0.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8k.plan.md) · **Assignee:** `bob-cli-w0.3` · **Size:** medium
**Created:** 2026-12-08 11:49:59 EST
**Plan:** [202612/audible\_books\_route.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/audible_books_route.md)

## Description

audible_metadata: fetch book metadata from the public catalog API, with product-page JSON-LD as the fallback (fail closed). Refuse series and podcasts. Attach first-party chapters fail-open behind highlights.audible.chapters, and download the cover. Everything is fixture-tested through fake curl.

## Dependencies

- **Depends on:** [bob-cli-w0.2](bob-cli-w0.2.md) ✓ · ⧖ 2026-12-08
- **Blocks:** [bob-cli-w0.5](bob-cli-w0.5.md) ◐ · ⧖ 2026-12-08
- **Blocks:** [bob-cli-w0.7](bob-cli-w0.7.md) ◐ · ⧖ 2026-12-08

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w0.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w0.3/README.md) | [bob-cli-w0.3](bob-cli-w0.3.md) | 0 |
