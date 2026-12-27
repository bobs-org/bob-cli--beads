# Bead: bob-cli-18p — Snapshot keep test sometimes fails to copy the stamped PDF under load

[Bead Pages](../README.md) / bob-cli-18p

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-183.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.land/README.md) · **Size:** large
**Created:** 2026-12-27 06:33:48 EST

## Description

Failed once in a full `cargo test --lib` run under load on athena, on 2026-12-26 (bob-cli-183.1.1, note #3). Then it passed 6 of 6 reruns of its module and the next full lib run on the same tree. That phase does not touch snapshots.

The reading state was `reading_copy_failed` instead of `queued`: `copy PDF /tmp/bob-prose-reading-<pid>-<nanos>/stamped.pdf to temporary file .../xlib/notes/.eat_section_inner_261215.pdf.<pid>.tmp: No such file or directory`.

The message does not say whether the source or the target was missing. The scratch folder comes from `ScratchDir::create("prose-reading")` in `src/native/highlights_ref/workdir.rs`, and the temporary target is named only by process ID, which every test in the binary shares. First step: make the message name the missing side.

---

\## Flake report

- **Test:** `native::snapshots::keep::tests::an_unrelated_record_edit_keeps_a_version_but_reprints_nothing`
- **Repro:** `cargo test --lib native::snapshots::keep`

1 failure in 2 full lib runs under load on athena, then 6 of 6 passes of the module alone on the unchanged tree.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-18p: Snapshot keep test sometimes fails to copy the stamped PDF under load [open]"]
```
