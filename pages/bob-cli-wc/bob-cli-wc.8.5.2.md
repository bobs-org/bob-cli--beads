# Bead: bob-cli-wc.8.5.2 — Live Record Link dates, snippets, jumps, and deploy (bob-plugins)

[Bead Pages](../README.md) / [bob-cli-wc.8.5](bob-cli-wc.8.5.md) / bob-cli-wc.8.5.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wc.8.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.land.md) · **Assignee:** `bob-cli-wc.8.5.2` · **Size:** medium
**Created:** 2026-12-10 00:54:55 EST · **Closed:** 2026-12-10 01:52:04 EST
**Plan:** [202612/record\_links\_finish.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_links_finish.md)

## Description

record-links-live: in bob-ledger-tools, derive mention stamp dates from note text so dates and newest-mention snippets work against the real ListItemCache. Pick fallback snippets in document order without frontmatter mentions, scroll jumps in Reading mode, keep in-flight snippets from sticking, and use an eye-off icon. Make the fixtures and tests realistic, correct the docs, then build, commit, and run bob plugins sync.

## Notes

[2026-12-10T06:52:04Z · bob-cli-wc.8.5.2] Implemented Record Link date, snippet, jump, hidden-row icon, footer, and ladder fixes; updated docs and fixtures. Verified npm run build, focused suites (64 passing), npm test including unit/perf, npm run validate, and npm run docs:check. Synced bob-ledger-tools; deployed main.js/styles.css match source and bob plugins list reports synced. Obsidian was not running, so the sase_blog_zettel UI pass is unverified.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.8.5.2][1] | Need phase notes and final epic decisions for the assigned implementation | 3 |
| read-by | [agent:bob-cli-wc.8.5.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-wc.8.5.land--2][3] | Reread child phase notes before landing and ancestor review | 1 |
| read-by | [agent:bob-cli-wc.8.5.land--3][3] | Verify the plugin fixes, tests, deployment, and notes before closing the epic | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.5.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.5.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.land.md

<!-- sase:referenced-by:end -->
