# Bead: bob-cli-37 — bob highlights clip: --from-chrome Mac capture and a Bob Mac Capture/Shortcuts entry point

[Bead Pages](../README.md) / bob-cli-37

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-35.land` · **Size:** large
**Created:** 2026-10-01 04:19:34 EDT

## Description

\## Feature proposal

Add a Mac-native entry point for `bob highlights clip` (proposed by phase bob-cli-35.5 of epic bob-cli-35, recorded by bob-cli-35.land):

- `bob highlights clip --from-chrome` on macOS: capture the article from the frontmost Google Chrome tab (the page Bryan is already reading, already past any bot wall or login), instead of launching a fresh automated browser. It would feed the existing `--html` replay path (adapter protocol v1, `capture.mode: html-file`) with the tab's URL and saved DOM.
- A Bob Mac Capture (bob-mac-capture repo) or macOS Shortcuts action that spawns `bob highlights clip <URL>` for the current tab and shows the `ok`/`error:`/`hint:` result. Per decision `mac-capture-is-a-thin-client`, the Mac app must only run bob and render what it returns; it never parses or renders the article itself.

Context: `bob highlights clip` landed in epic bob-cli-35 (commits fd12809, e355016, 44bfe58, 5c6e2ad, a35b255; contract in docs/highlights-clip.md). Today a Mac user must run the CLI by hand, and bot-protected sites need headed Chrome (athena under Xvfb) or a manual Save Page As + `--html FILE`.


The approved epic plan plan:202610/web_url_highlights_clip.md lists `--from-chrome` and a Mac entry point under "Out of scope", and epic bob-cli-35 delivered only the Linux-verified CLI. This work spans bob-cli and bob-mac-capture (a capture-contract change across both repos) and needs its own plan.

## Notes

[2026-10-07T14:33:58Z · 0xs] fold_ref_clip_into_create landed: the entry point is now `bob ref create <URL>` (web-article route); `--from-chrome` should feed `create`'s `--html` replay path. `clip` survives only as a permanent hidden alias.

[2026-10-07T16:16:14Z · bob-cli-52.land] FYI from bob-cli-52 (URL routing epic, proposed by bob-cli-52.9 note #8): Bob Mac Capture now queues bare links for the reading queue. A lone public URL captured in the panel becomes a kind:ref item, a durable ref job clips it in the background through the shared ingest (the same engine as bob ref create), and a failed clip falls back to the inbox task. So the 'Bob Mac Capture entry point' half of this bead is partly covered; --from-chrome (clipping the page as rendered in Bryan's logged-in Chrome) is still open.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-37: bob highlights clip: --from-chrome Mac capture and a Bob Mac Capture/Shortcuts entry point [ready]"]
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
