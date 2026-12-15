# Bead: bob-cli-39 — bob highlights clip: design recapture and versioning for already-captured URLs

[Bead Pages](../README.md) / bob-cli-39

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-35.land` · **Size:** large
**Created:** 2026-10-01 04:19:49 EDT · **Closed:** 2026-10-27 14:42:19 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-80][1] | Shares the recapture/versioning design space for already-captured URLs; the bob-cli-7v plan points --absorb at bob-cli-39 |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-80/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Design recapture and versioning for already-captured URLs in `bob highlights clip` (proposed by phase bob-cli-35.5 of epic bob-cli-35, recorded by bob-cli-35.land).

Today dedupe is strict by design: a URL whose dedupe key matches any `ref/**.md` frontmatter `source_url` is refused even with `--force` (hint: "open the note, or delete it to recapture"), and an xlib hit is refused unless `--force` targets the same intake path. There is no way to take a fresh snapshot of an updated article while keeping the existing ref note, its Highlights annotations, and its `^ref` lifecycle task. A design should decide how a recapture is stored (new versioned PDF stem vs replacing the library PDF), how the ref note and existing highlights/sidecar carry over, how `captured` changes, and how `scan` treats the transition.

Relevant code: src/native/highlights_ref/clip.rs (collect_recorded_source_urls, check_dedupe), src/native/highlights_ref/clip_url.rs (dedupe key), scan/sync in src/native/highlights_ref/; contract in docs/highlights-clip.md ("Marker fields and dedupe").


plan:202610/web_url_highlights_clip.md decided "Library PDFs are never overwritten" and refuses ref-note duplicates even with --force; recapture and versioning were deliberately deferred. Epic bob-cli-35 implemented that strict v1 contract; changing it is a separate design decision touching scan and the vault's ref-note lifecycle.

## Notes

[2026-10-07T01:26:27Z · bob-cli-4w.9] legacy-capture (bob-cli-4w.9) landed: a URL recorded only by legacy notes without source_pdf now captures with a warning instead of refusing. PDF-backed recapture and versioning remain open.

[2026-10-07T14:34:06Z · 0xs] fold_ref_clip_into_create landed: the entry point is now `bob ref create <URL>` (web-article route) for recapture and versioning. `clip` survives only as a permanent hidden alias.

[2026-10-27T18:42:19Z · 14v] Verified 2026-10-27: bob-cli-c9 (closed 2026-10-26; phases c9.1-c9.6) and bob ref create --help 'Recapture' section on bob 0.4.0 cover every design question this task posed: versioned stems (<root>__vN with earlier/later links in bob ref list/show JSON), in-place overwrite of single-URL web captures preserving the note, id, and reading task, annotated overwrite archiving authored prose to ref_history/, and the scan/identity transitions. The adjacent --absorb proposal stays open as bob-cli-80 (partial overlap still refuses under every mode).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-39: bob highlights clip: design recapture and versioning for already-captured URLs [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.3s.cld][2] | Related to bob ref naming, JSON output, and URL dedup design | 1 |
| read-by | [agent:research.3s.final][3] | Verify status of beads cited by bob ref research reports (JSON flag, noun policy, clip dedupe) | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3s.cld/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3s.final/README.md

<!-- sase:referenced-by:end -->
