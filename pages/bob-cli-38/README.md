# Bead: bob-cli-38 — bob highlights clip: --mode page, image rescue for dropped figures, and --keep-source DIR

[Bead Pages](../README.md) / bob-cli-38

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-35.land` · **Size:** large
**Created:** 2026-10-01 04:19:42 EDT

## Description

\## Feature proposal

Extend `bob highlights clip` beyond reader mode (proposed by phase bob-cli-35.5 of epic bob-cli-35, recorded by bob-cli-35.land):

- `--mode page`: print the live page (facsimile) instead of re-typesetting the Defuddle extraction with the Bob reader template, for pages where reader mode loses layout that matters.
- Image rescue: when the adapter's fidelity check warns "page showed N large images below the title; extraction kept M", recover the dropped figures from the cleaned snapshot and insert them rather than only warning.
- `--keep-source DIR`: keep the captured source (cleaned snapshot HTML, article.json, localized assets) in a caller-chosen directory for debugging or archiving, beyond today's `BOB_WEB_CLIP_KEEP_WORKDIR=1` scratch-dir retention.

Relevant code: scripts/web_clip/web_clip_adapter.py (fidelity verdict, image localization), scripts/web_clip/web_clip_render.py, src/native/highlights_ref/clip.rs; contract in docs/highlights-clip.md.


plan:202610/web_url_highlights_clip.md declares "Reader mode only in v1" and lists `--mode page`, `--keep-source`, and image rescue under "Out of scope". Epic bob-cli-35 shipped reader mode with fail-closed/warn fidelity checks as designed; these are new capabilities, not defects in it.

## Notes

[2026-10-07T14:34:02Z · 0xs] fold_ref_clip_into_create landed: the entry point is now `bob ref create <URL>` (web-article route) for page mode, image rescue, and `--keep-source`. `clip` survives only as a permanent hidden alias.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-38: bob highlights clip: --mode page, image rescue for dropped figures, and --keep-source DIR [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.3b.cld][2] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
