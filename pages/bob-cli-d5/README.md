# Bead: bob-cli-d5 — Web article extraction drops the language-mermaid class, so saved web sources catalog Mermaid diagrams as plain code

[Bead Pages](../README.md) / bob-cli-d5

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-d3.land` · **Size:** medium
**Created:** 2026-10-27 13:54:38 EDT · **Closed:** 2026-10-27 17:04:02 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-d3][1] | Epic whose saved web-article catalog this Mermaid classification feeds |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-d3/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `scripts/web_clip/web_clip_adapter.py (Defuddle 0.19.4 extraction in run_capture, before sanitize_html)`

Reported by epic phase bob-cli-d3.1 (PROPOSED FOLLOW-UP, 2026-10-27) while adding saved web-article sources; recorded by the bob-cli-d3 land agent, not independently reproduced by it.

Root cause: the web-clip adapter extracts articles with Defuddle 0.19.4 (`DEFUDDLE_VERSION` in `scripts/web_clip/web_clip_adapter.py`), whose code-block standardization drops the `language-mermaid` class from `<pre><code class="language-mermaid">`. bob-cli-d3.1 widened the nh3 sanitizer allowlist so `pre`/`code` keep `class`, and the self-test proves the sanitizer alone keeps `language-mermaid`, but the class is already gone by the time the sanitizer sees Defuddle's output.

Repro: capture an article whose body has a `<pre><code class="language-mermaid">graph TD ...</code></pre>` block (for example `bob ref create <url> -H scripts/web_clip/fixtures/article_basic.html -k` with `BOB_WEB_CLIP_KEEP_WORKDIR=1`). Inspect `render/source.html` and the saved `.bob/ref-sources/blogs/<stem>--<hash>/source.md` + `code.json`: the Mermaid block is a plain fence with no `mermaid` info string, so `code.json` records it as an ordinary code block (`lang` null) instead of `kind: "mermaid"`.

Likely fix: tag each `pre`/`code` language class in a `data-` attribute before Defuddle runs and restore it after extraction (or post-process Defuddle's output), then extend `--self-test` so the real capture path (not just `sanitize_html`) keeps `language-mermaid`.


Web-article references (bob-cli-d3 saved sources) catalog Mermaid diagrams as ordinary code, so `bob ref code` and the Bob Mac Capture Copy card C picker label them as code with no language, and the saved `source.md` loses the ```mermaid fence. Copying still works; only the diagram classification and language marker are lost.

## Notes

[2026-10-27T21:04:02Z · bob-cli-da.2--2] Verified on this tree: just check-web-clip-adapter passed (monitor kn9bs7pxcq60). Isolated bob ref create of scripts/web_clip/fixtures/article_basic.html with -H -k -N da2-mermaid-class-src wrote render/source.html containing class="language-mermaid", source_markdown .bob/ref-sources/blogs/da2-mermaid-class-src--9a09d6ff5267/source.md with a ``` mermaid fence, and code.json block n=2 kind=mermaid lang=mermaid.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-d5: Web article extraction drops the language-mermaid class, so saved web sources catalog Mermaid diagrams as plain code [closed]"]
```
