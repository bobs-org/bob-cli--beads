# Bead: bob-cli-g2 — Keep 💡 source badges break under Jump to link (Ctrl+L): make them title-free without losing provenance

[Bead Pages](../README.md) / bob-cli-g2

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.175--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.175.md) · **Size:** large
**Created:** 2026-11-02 13:12:39 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-e1][1] | Both involve Markdown link titles leaking into derived outputs; e1 mints block IDs from link text while this bead keeps Ctrl+L URLs clean without losing Keep provenance |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-e1/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/gkeep/render.rs::parse_source_url`, `src/native/gkeep/migrate_tasks.rs`, `bob gkeep migrate-tasks --help`

Titled Keep badges (`[💡](https://keep.google.com/u/0/#NOTE/ID "Open in Google Keep")`) break the same way as the gcal badges fixed in plan:202611/gcal_badge_link_titles.md. The Jump to link plugin (mrj-jump-to-link 0.6.2, Ctrl+L) finds external links with `/\[[^[\]]+?\]\(.+?:\/\/.+?\)/g` and calls `window.open(captured)`; the capture runs to the first `)`, folding the `"title"` into the URL, which the browser encodes as `%20%22Open%20in%20Google%20Keep%22`.

Verified in the scratch-vault probe: titled 📅, 📍, and 💡 links opened `URL "title"`, while an untitled 📅 opened cleanly. Plain Obsidian handles titles, so only naive parsers break.

They need a separate change because the title is gkeep's provenance marker: `parse_source_url` accepts only the exact titled shape so ordinary links never create import history, `migrate_tasks.rs` writes and parses the titled form, and the help text documents it. Related (not duplicate): bob-cli-e1 covers link titles leaking into minted block IDs.

---

\## Bug

- **Location:** `src/native/gkeep/render.rs::parse_source_url, src/native/gkeep/migrate_tasks.rs, bob gkeep migrate-tasks --help`

Write a Keep source badge as [💡](https://keep.google.com/u/0/#NOTE/ID "Open in Google Keep"), then trigger mrj-jump-to-link 0.6.2 (Ctrl+L) in editing mode: its regex /\[[^[\]]+?\]\(.+?:\/\/.+?\)/g captures through the first ), so window.open receives 'URL "title"' and the browser encodes it as URL%20%22Open%20in%20Google%20Keep%22. Verified in the scratch-vault probe for 📅/📍/💡 links; untitled badges open cleanly.

Ctrl+L on every 💡 badge opens a corrupted Keep URL; the title cannot simply be dropped because parse_source_url only accepts the exact titled shape and migrate-tasks depends on it for import history.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-g2: Keep 💡 source badges break under Jump to link (Ctrl+L): make them title-free without losing provenance [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:175--1][1] | Need the candidate Keep badge report before corroborating the gcal plan follow-up | 1 |
| read-by | [agent:research.3b.cdx][2] | Check high-cost workflow failures and data integrity alternatives before final ranking | 1 |
| read-by | [agent:research.6i.grk][3] | Verify highest-impact product-bug task beads against current code | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.175.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md

<!-- sase:referenced-by:end -->
