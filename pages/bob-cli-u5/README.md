# Bead: bob-cli-u5 — Corpus gate counts authored '@foo\\^bar' text as a raw block-ID residue and fails

[Bead Pages](../README.md) / bob-cli-u5

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ts.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.land.md) · **Size:** small
**Created:** 2026-12-03 18:48:30 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ts][1] | Album editions epic extended this gate to render albums; its acceptance needs the gate to pass |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ts/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-ts.6 (note #1, PROPOSED FOLLOW-UP "Album metadata prints raw wikilinks and block IDs" — the separately reported bob.md residue), triaged by the bob-cli-ts land agent on 2026-12-03.

Repro: render bob.md with `BOB_HIGHLIGHTS_KEEP_WORKDIR=1 bob ref create bob --output /tmp/x/bob.pdf --no-audio` and run the gate's `scan_render_residue` regex over the kept projected.md: its single `\^[A-Za-z0-9-]+` hit is authored prose in a LINKS relation row, `Obsolete \\ task search in favor of \@foo\^bar syntax\!`, not a leaked Obsidian block ID. The corpus gate counts it as `bob.md: 1 raw block-ID label(s) outside code` and exits 1.

Root cause: scripts/dev/note_snapshot_corpus_gate `scan_render_residue` matches any `^word` after stripping links and code spans, including a backslash-escaped caret inside authored text (`\^bar` after `@foo`). Fix: only count carets that look like leaked block references (e.g. preceded by whitespace/`#`/start, not by a backslash escape or a word/route character), and cover the `@foo\^bar` case in scripts/dev/note_snapshot_corpus_gate_test.

Impact: the whole-vault corpus gate fails on a false positive, so it cannot pass on the live vault.

---

\## Bug

- **Location:** `scripts/dev/note_snapshot_corpus_gate scan_render_residue`

Render bob.md with BOB_HIGHLIGHTS_KEEP_WORKDIR=1 and apply the gate regex \^[A-Za-z0-9-]+ to projected.md: the only hit is authored '\@foo\^bar syntax'

Whole-vault corpus gate exits 1 on a false positive and cannot pass on the live vault

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-u5: Corpus gate counts authored '@foo\\^bar' text as a raw block-ID residue and fails [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ts.land][1] | Verify link from lander triage landed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.land.md

<!-- sase:referenced-by:end -->
