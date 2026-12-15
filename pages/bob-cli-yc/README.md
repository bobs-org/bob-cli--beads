# Bead: bob-cli-yc — bob prose align offers a title-repeating body H1 as a new album section and flags order drift

[Bead Pages](../README.md) / bob-cli-yc

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y7.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.land/README.md) · **Size:** medium
**Created:** 2026-12-15 00:32:57 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-y7][1] | Follow-up triaged from epic bob-cli-y7's phase notes |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-y7/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-y7.5 (note #1, PROPOSED FOLLOW-UP) and triaged by the bob-cli-y7
land agent.

What happens: a prose note whose body opens with an H1 such as `# Why I built SASE`,
followed by `##` sections that the bound album matches, gets that H1 as an Align item
`h<line>` of kind `heading` with default `add`. The report's
`prose.unmatched_headings` lists it with action `add`, `align.pending` counts it, and
`align.order_drift` is true, because the matched choices nest under the H1 in the
headings but are roots in the album. The merged Outline paints the H1 as "not in
album", and the `⇄ Align 1` chip never clears unless the album gains a choice for the
page title.

Root cause: in src/native/albums/prose_align.rs, `post_only()` and `threshold()`
treat every unclaimed heading as a candidate. A level-1 heading is shallower than the
matched level, so it defaults to `add`. That follows the approved epic contract
("post-only heading at or above album depth → add"), and Bob Prose numbering also
counts the shallowest level as depth 1. But Bob Prose already has an info finding,
`title-heading` (src/native/prose/findings.rs `title_heading`), for a first section
that repeats the file stem or `title:`, with the hint "Delete the heading". So Bob Prose
treats that heading as page-title noise, not a section.

Proposed remedy, which needs Bryan's call:
1. Exclude a heading that `title_heading` flags from the Align candidates, the
   threshold, parent inference, `unmatched_headings`, and order drift.
2. Do it in both repos: the plugin's merged model
   (bob-plugins plugins/bob-ledger-tools/src/249pa-plugin-prose-outline-merged-model.js)
   marks a live heading missing from `unmatched_headings` as stale, so it would sit on
   the updating stamp forever.
3. Decide what the Outline shows for that row: nothing, or a dimmed title row.

The alternative is to keep today's behavior and let the `title-heading` finding drive the
author to delete the H1. No live prose note in ~/bob has a body H1 today
(sase_blog_contents, word_of_day, and _templates/new_prose all have none).

---

\## Bug

- **Location:** `src/native/albums/prose_align.rs post_only()/threshold() and prose_report unmatched_headings; bob-plugins 249pa-plugin-prose-outline-merged-model.js live join`

In a scratch vault, bind an album to a prose note whose frontmatter has
`title: My Post`, and whose body is `# My Post` followed by `## Intro` and `## Body`,
with album choices Intro and Body. Run `bob prose align <note> -f json`. The H1 shows up
as item `h<line>` (kind heading, action add), pending is 1, and order_drift is true.
bob-cli-y7.5 reproduced the same in a scratch vault against a debug bob from master.


Low today: no live prose note has a body H1. Any note that keeps a title H1 gets a
permanent `⇄ Align 1` chip and a "not in album" row. `gB Enter` would add a
record-less root choice named after the page title.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-yc: bob prose align offers a title-repeating body H1 as a new album section and flags order drift [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y7.land][1] | Confirm triage links and status | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.land/README.md

<!-- sase:referenced-by:end -->
