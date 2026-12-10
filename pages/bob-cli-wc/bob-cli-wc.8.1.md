# Bead: bob-cli-wc.8.1 — Record Link index correctness (bob-plugins)

[Bead Pages](../README.md) / [bob-cli-wc.8](bob-cli-wc.8.md) / bob-cli-wc.8.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wc.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.land.md) · **Assignee:** `bob-cli-wc.8.1` · **Size:** medium
**Created:** 2026-12-09 19:32:12 EST
**Plan:** [202612/record\_links\_landing\_fixes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_links_landing_fixes.md)

## Description

links-index-fixes: fix the bob-ledger-tools Record Link index so #hide subtrees use Obsidian list parent line numbers with a cycle guard, frontmatter links count, metadata resolved events stay incremental and notify only changed records, snippets drop hidden text and italic stamps, and row dates come from mention stamps.

## Notes

[2026-12-10T00:48:30Z · bob-cli-wc.8.1] PROPOSED FOLLOW-UP: bob-plugins npm run docs:check search-smoke fails on mounted bob-cli origin/master because query URL %l @route is findable at many capture headings, not only /reference/capture-syntax/#url-listen — distinct from bob-cli-fo (token-coverage literals). Reproduced on this phase after inventory/lint/lychee passed; not caused by docs/record-card.md or docs/records.md.

[2026-12-10T00:48:44Z · bob-cli-wc.8.1] PROPOSED FOLLOW-UP: index newestDate is the newest mention stamp from first-level listItems.original when present; production ListItemCache has no original, so live dates stay null unless 8.2 fills them via exported recordLinkIndexMentionStamp on the cachedRead it already does for snippets.

## Dependencies

- **Blocks:** [bob-cli-wc.8.2](bob-cli-wc.8.2.md) ◐ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wc.8.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.1.md) | [bob-cli-wc.8.1](bob-cli-wc.8.1.md) | 0 |
