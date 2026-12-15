# Bead: bob-cli-93 — Render SVG image embeds as fitted vector PDFs in note imports

[Bead Pages](../README.md) / bob-cli-93

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-8y.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-8y.land.md) · **Size:** large
**Created:** 2026-10-17 22:32:30 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-85][1] | Related PDF rendering context; different scope, see task description |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-85/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Proposed by bob-cli-8y.4 note #4. Design safe offline SVG-to-PDF rendering using the existing adapter batch infrastructure where appropriate, then feed vector PDFs into the snapshot pipeline. Evidence: docs/highlights-create.md explicitly documents SVG placeholders; note_snapshot/assets.rs process_image returns no result for AssetMediaKind::Svg and tests assert that behavior. Preserve visible per-image fallback, no network, scratch lifetime, and selectable/static text when SVG contains text. Define the protocol extension and font behavior before implementation.

Mermaid epic bob-cli-8y A10 explicitly excludes SVG image embeds; existing snapshot behavior documents them as unsupported. This is not caused by the Mermaid implementation and is distinct from bob-cli-85 web-article variable-font quote corruption.

## Notes

[2026-11-17T16:13:01Z · 1dh] 2026-11-17 triage: epic bob-cli-k6 shipped vector SVG output for plain Markdown renders only and its Out of scope section leaves the note-snapshot route to this bead; note_snapshot/assets.rs:48 still turns SVGs into placeholders. Smaller now that the renderer exists.

## References

- [bead:bob-cli-8y.4](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8y/bob-cli-8y.4.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-93: Render SVG image embeds as fitted vector PDFs in note imports [ready]"]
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
