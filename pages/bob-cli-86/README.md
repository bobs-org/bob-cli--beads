# Bead: bob-cli-86 — Gist clips record a numeric author (262588213843476) and an \<owner\>/\<file\>.md title

[Bead Pages](../README.md) / bob-cli-86

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-7x.land` · **Size:** large
**Created:** 2026-10-15 19:14:46 EDT · **Closed:** 2026-10-25 07:41:01 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-7x][1] | Epic that proposed this follow-up; its namer phase stopped minting the opaque stem and its acceptance phase renamed the live gist |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-7x/README.md

<!-- sase:links:end -->

## Description

Proposed by the bob-cli-7x epic plan (plan:202610/bob_ref_rename.md, phase `namer`, and its "Out of scope" list: "The gist's bad title and author host metadata"). The `namer` phase (bob-cli-7x.1) was told to record this as a PROPOSED FOLLOW-UP but never did; the bob-cli-7x land agent files it here.

\## Evidence (live vault, read-only)

`ref/blogs/karpathy_llm_wiki.md` (formerly `442a6bf555914893e9891c11519de94f.md`), captured 2026-10-15 by `bob ref create https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f`:

\```
title: karpathy/llm-wiki.md
author: "262588213843476"
published: 2026-04-04
source_url: "https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f"
\```

- `author` is an opaque number, not `karpathy` (the gist owner is in the URL path and on the page).
- `title` is the gist's `<owner>/<filename>` page title, file extension included, rather than a human title (for example the Markdown's first heading).

\## Where to look

The web-clip adapter's metadata layering: `scripts/web_clip/web_clip_adapter.py` `layer_author` (around line 252) and its call site (around line 1519) that layers JSON-LD, meta (`articleAuthor`/`author`), byline, and Defuddle author candidates. One of those sources yields the numeric value for gist.github.com pages. A host-specific rule (gist owner from the URL path, or rejecting all-digit author candidates) and a title cleanup for `<owner>/<file>.md` gist titles are the likely remediations; confirm against a captured gist page before choosing.

\## Notes

- Existing references never change automatically; fixing the live note's `author`/`title` is a separate manual edit (`title:` edit plus `bob ref sync lib/blogs/karpathy_llm_wiki.pdf -p frontmatter -w`, per docs/ref.md).
- The stem side of this incident (opaque hex stems, `.md` in title-derived stems) is handled by bob-cli-7x, not here.

---

\## Bug

- **Location:** `scripts/web_clip/web_clip_adapter.py layer_author (~line 252) and its call site (~line 1519)`

bob ref create https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f -d (or inspect live ~/bob/ref/blogs/karpathy_llm_wiki.md frontmatter): author is "262588213843476" and title is "karpathy/llm-wiki.md".

Every GitHub gist reference gets a meaningless author and a filename-shaped title, which shows in bob ref list/show, Bob Refs, and title-derived names.

## Notes

[2026-10-25T11:41:01Z · bob-cli-an.6.6.6.5.6.5.land] Fixed by batch-7 phase .2 commit e3754c0d: for gist.github.com final URLs the web-clip adapter takes the author from the owner/id path (karpathy, provenance gist-owner) and the title from the first Markdown H1 across Gist files, falling back to the first readable filename (provenance gist-filename); explicit CLI title/author overrides still apply afterward, and non-Gist numeric authors stay eligible (self-test control). Offline fixtures gist_karpathy.html and gist_multiple_no_h1.html exercise the browser path. Lander re-verified 2026-10-25: just check-web-clip-adapter exits ok with the browser fixture path executing (no no-browser skip); Rust contract test capture_success_preserves_gist_metadata_and_provenance passes; just check exit 0. Existing live references are not rewritten (separate manual edit per docs/ref.md).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-86: Gist clips record a numeric author (262588213843476) and an &lt;owner&gt;/&lt;file&gt;.md title [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.2][1] | Need complete phase and target notes before implementation | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.land][2] | Need current status and notes of batch-7 target tasks and the bi prerequisite | 1 |
| read-by | [agent:bob-cli-an.6.land][3] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
