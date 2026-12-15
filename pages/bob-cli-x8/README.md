# Bead: bob-cli-x8 — Long inline-code tokens such as hashes overflow narrow table cells and overprint the next columns

[Bead Pages](../README.md) / bob-cli-x8

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1m2--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1m2.md) · **Size:** medium
**Created:** 2026-12-12 09:17:57 EST

## Description

A long inline-code token with no separator, such as a SHA-256 hash, overflows a narrow table cell and prints on top of the columns to its right.

**Root cause.** The `Code` handler of `PANDOC_CODE_BREAK_FILTER` in `src/native/highlights_ref/create.rs` adds `\allowbreak{}` only after the characters in `SEPARATORS` (`/_-.:,`). A hex hash or other unbroken token has none, so TeX has no legal break and the token sticks out of the cell.

**Scope note.** This is inline code only. Fenced and indented blocks now wrap inside tokens through `code_blocks.tex` (plan:202612/ref_code_block_overflow.md, which lists this as out of scope and asks for this bead). Prose inline code has the same gap but rarely shows it, because a full-width line usually fits the token. A fix should prefer existing separators and only break inside a token that cannot otherwise fit.

That plan's corpus render of 552 preserved sources found 16 references that still have text outside the text area after the block fix. The remaining text was table cells, table headers, inline code, and URLs.

---

\## Bug

- **Location:** `src/native/highlights_ref/create.rs: PANDOC_CODE_BREAK_FILTER, function Code and SEPARATORS`

Render a six-column pipe table (File, Digest, Size, Mode, Owner, State) whose Digest cells hold a 64-character hex hash in backticks with 'bob ref create', then run 'pdftotext -bbox'. On 9ce4b7f3 plus the block fix, the hash spans x=115.8 to x=480.1 while Size starts at x=385.1, Mode at x=423.1, and Owner at x=461.1, so three columns are overprinted.

Digest, commit, and ID tables in research reports become unreadable in the PDF, and selecting those cells for highlights picks up mixed text.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-x8: Long inline-code tokens such as hashes overflow narrow table cells and overprint the next columns [ready]"]
```
