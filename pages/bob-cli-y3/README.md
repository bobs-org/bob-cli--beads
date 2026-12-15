# Bead: bob-cli-y3 — y in the album Schema Card misses the YAML line in Live Preview

[Bead Pages](../README.md) / bob-cli-y3

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-xs.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md) · **Size:** small
**Created:** 2026-12-14 09:42:39 EST

## Description

Proposed by bob-cli-xs.9 (note #1, PROPOSED FOLLOW-UP) and triaged by the bob-cli-xs land agent. It predates the epic: the epic only added one more caller (the Prose row).

docs/albums.md says `y` jumps to the YAML line in Source mode. In Live Preview it doesn't. The cursor lands on the first body line instead.

Root cause: `albumHeaderJumpYaml` in plugins/bob-ledger-tools/src/241v-plugin-album-header.js opens the note with `{ mode: "source" }` but without `source: true`, so Live Preview stays on and pushes the cursor out of the hidden frontmatter. Two sibling jumps already pass both: 248c-plugin-bank-setup-hosts.js:363 and 298m-plugin-property-editor-entrypoints.js:597. Do the same here in both branches (`openFile` and `setViewState`), and make sure the YAML excursion still restores Live Preview afterwards (242e-plugin-album-yaml-excursion.js).

---

\## Bug

- **Location:** `bob-plugins plugins/bob-ledger-tools/src/241v-plugin-album-header.js:261 albumHeaderJumpYaml`

In Obsidian desktop, open an album note in Live Preview, press `=` to open the Schema Card, select any field row (or the Prose row), and press `y`. The cursor lands on the first body line, not on that field's YAML line. Seen by bob-cli-xs.9 in real Obsidian over a scratch vault; confirmed in the source by the land agent.


The documented jump to a field's YAML line lands in the body, so Bryan has to find the line by hand.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-y3: y in the album Schema Card misses the YAML line in Live Preview [ready]"]
```
