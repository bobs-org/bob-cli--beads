# Bead: bob-cli-uq — tall\_callouts note-snapshot profile test panics when pdftotext is not installed

[Bead Pages](../README.md) / bob-cli-uq

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-up.land` · **Size:** small
**Created:** 2026-12-06 03:24:44 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-9i][1] | Same skip-with-reason remediation already applied to the Mermaid diagram pdftotext tests |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-9i/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-up.5 (note #1) and earlier observed by bob-cli-up.3 (note #2) during epic bob-cli-up; reproduced by the bob-cli-up land agent.

`native::highlights_ref::note_snapshot::profile::tests::tall_callouts_and_embeds_break_across_pages_with_all_text_present`
(src/native/highlights_ref/note_snapshot/profile.rs ~1734) runs `std::process::Command::new("pdftotext")` with
`.expect("extract framed text")`, so on a host without poppler-utils it panics with
`extract framed text: Os { code: 2, kind: NotFound, ... }` before asserting anything. apollo has no pdftotext
(`which pdftotext` → not found), so `just check` there always fails this one bob-obsidian lib test.

Root cause: the test is not gated on pdftotext. A sibling test in the same file already gates correctly
(profile.rs ~1544-1549: probe `pdftotext -v`, `eprintln!("skipping pdftotext checks: pdftotext is required")`, return),
and bob-cli-9i applied the same skip-with-reason pattern to the Mermaid diagram tests.

Fix: probe for pdftotext at the top of the text-extraction block and skip those assertions with a reason when it is
missing (keep the lopdf-based assertions that follow, which need no external tool), or replace the extraction with
an in-process path (lopdf / mutool) so the coverage survives on apollo.

---

\## CI failure

- **Node:** `native::highlights_ref::note_snapshot::profile::tests::tall_callouts_and_embeds_break_across_pages_with_all_text_present`

Deterministic: the test spawns pdftotext with .expect(), and apollo has no pdftotext binary, so it fails at process spawn (ENOENT) on every run and every tree since f8f88e6e (bob-cli-ts.1).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-uq: tall_callouts note-snapshot profile test panics when pdftotext is not installed [ready]"]
```
