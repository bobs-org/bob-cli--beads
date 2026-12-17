# Bead: bob-cli-10h — Bob Refs Copy card: export a reference's carried original files byte-exact

[Bead Pages](../README.md) / bob-cli-10h

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-10a.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.land/README.md) · **Size:** large
**Created:** 2026-12-17 00:30:05 EST

## Description

\## Feature proposal

Proposed by the bob-cli-10a plan's 'Follow-ups (not in this epic)' list; triaged by the bob-cli-10a land agent. bob-cli-10a.4 copies linked outside-vault files (images, SVG, Markdown, PDF, media) write-once into _generated/ref-files/<type>/<stem>--<hash12>/... and records them in code.json files[] (kind carried, path, sha256, bytes). Add an Originals row to the Bob Refs Copy card in bob-mac-capture that lists a reference's carried files and exports one byte-exact (the incident asked the reader to attach an original screenshot). Per decisions:mac-capture-is-a-thin-client, bob-cli should expose the list through a versioned JSON read (for example in bob ref links or ref_library::code) and Swift should only render and export it.

bob-cli-10a guarantees that links in rendered PDFs open; a new Mac Capture UI surface and its bob-cli JSON contract are separate product work in another repository.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10h: Bob Refs Copy card: export a reference's carried original files byte-exact [open]"]
```
