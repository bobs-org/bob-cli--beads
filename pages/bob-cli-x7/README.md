# Bead: bob-cli-x7 — Vault-note snapshots print '\> ' before every line of a fence inside a quote or callout

[Bead Pages](../README.md) / bob-cli-x7

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1m2--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1m2.md) · **Size:** small
**Created:** 2026-12-12 09:17:50 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-87][1] | Epic phase 87.2 (8da66156) introduced parse_callout/parse_fence, where quoted fences keep their raw prefix |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-87/README.md

<!-- sase:links:end -->

## Description

`bob ref create` on a vault note prints `> ` in front of every line of a fenced code block that sits inside a quote or callout. The same wrong text goes into the render-time code catalog, so `bob ref code` would copy it too.

**Root cause.** In `src/native/highlights_ref/note_snapshot/obsidian.rs`, `parse_callout` strips the quote prefix into each line's `text` and records it in `source_prefix`, but clones `raw` unchanged. `parse_fence` then builds the block from `line.raw`, which still holds the `> ` prefix.

**Fix direction.** Build the fence body from the source line with `source_prefix` removed, at every nesting depth, without losing the code's own indentation or tabs. Keep top-level fences byte-identical. Add a projection test plus a catalog assertion for a fence in a callout, in a plain quote, and in a nested callout.

Only the snapshot route is affected. The generic Markdown route (and `-M/--plain`) uses pandoc's own quote parsing and is correct. Found while implementing plan:202612/ref_code_block_overflow.md, which lists it as out of scope and asks for this bead.

---

\## Bug

- **Location:** `src/native/highlights_ref/note_snapshot/obsidian.rs: parse_fence joins line.raw; parse_callout leaves raw unstripped`

Make a vault note containing a callout with a fence: '> [!tip] Title', '>', '> ```sh', '> echo hello', '> ```'. Run 'bob ref create <note> -o /tmp/qf.pdf -P <parent>' and then 'pdftotext -layout /tmp/qf.pdf -'. It prints '> echo hello'; expected 'echo hello'. Reproduced on 9ce4b7f3 on 2026-12-12, and again with a 70-line fence, where every line had the prefix.

Every quoted or callout code block in a vault-note snapshot prints and catalogs text that is not the author's code, so a copied command starts with a shell redirect.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-x7: Vault-note snapshots print '&gt; ' before every line of a fence inside a quote or callout [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6m.cld][1] | Compare with the footnote defect | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6m.cld/README.md

<!-- sase:referenced-by:end -->
