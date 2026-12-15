# Bead: bob-cli-u4 — Tab-indented paragraph projects as escaped prose with its tab, so pandoc prints it as a 554pt verbatim block

[Bead Pages](../README.md) / bob-cli-u4

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ts.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.land.md) · **Size:** small
**Created:** 2026-12-03 18:48:25 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-u0][1] | Same note_snapshot projection/serializer module with open golden work |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-u0/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-ts.6 (note #1, PROPOSED FOLLOW-UP "Whole-corpus overfull box"), triaged and root-caused by the bob-cli-ts land agent on 2026-12-03 with the installed bob.

Repro: `BOB_HIGHLIGHTS_KEEP_WORKDIR=1 bob ref create body --output /tmp/x/body.pdf --no-audio` warns `Overfull \hbox (554.25334pt too wide) in paragraph at lines 462--462`. ~/bob/body.md line 11 is a single tab-indented line (`\tTasks related to taking care of your body … direct `parent`).`). The projected.md in the kept workdir serializes it as a paragraph that still starts with the tab, with every ASCII punctuation backslash-escaped (`…field \(recursively … task\'s direct `parent`\)\.`). Pandoc then reads the tab-led line as an indented code block, so note.tex emits `\begin{verbatim}` containing the literal backslashes and one unbreakable 554 pt line.

Root cause: the snapshot Obsidian projection (src/native/highlights_ref/note_snapshot/obsidian.rs / serialize.rs) keeps leading indentation on a paragraph it has already escaped as prose. Either recognise the line as an indented code block (Obsidian reading view renders it as code) and emit a fenced code block with raw text, or strip leading indentation from paragraph lines before serializing. Add a projection golden for a tab-indented and a 4-space-indented paragraph after a heading/frontmatter.

Impact: affected notes print garbled escaped text in a verbatim box that runs off the page; the corpus gate fails on the overfull warning.

---

\## Bug

- **Location:** `src/native/highlights_ref/note_snapshot/obsidian.rs paragraph projection / serialize.rs`

bob ref create body --output /tmp/x/body.pdf --no-audio  # Overfull hbox 554.25pt; projected.md line starts with a tab and escaped punctuation

Affected notes print garbled backslash-escaped text in a verbatim line that runs off the page; corpus gate fails

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-u4: Tab-indented paragraph projects as escaped prose with its tab, so pandoc prints it as a 554pt verbatim block [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ts.land][1] | Verify link from lander triage landed | 1 |
| read-by | [agent:research.6i.mus][2] | Review task beads to identify real bugs for ranked epic list | 1 |
| read-by | [agent:research.6m.cld][3] | Compare with the footnote defect | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.mus/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6m.cld/README.md

<!-- sase:referenced-by:end -->
