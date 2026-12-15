# Bead: bob-cli-qf — bob-plugins docs:check rejects duplicate metadata in capture-bullets memory frontmatter

[Bead Pages](../README.md) / bob-cli-qf

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-q8.10.land` · **Size:** small
**Created:** 2026-11-26 07:17:51 EST · **Closed:** 2026-11-27 10:08:00 EST

## Description

Reproduction: run npm run docs:check from bob-plugins. After it refreshes its bob-cli docs checkout to 9e94d1b1, generated-drift validation rejects sase/memory/decisions/capture-bullets-mirror-the-task-block.md as invalid YAML because metadata appears twice (the second key is at line 14). bob-docs lint passes; the generated-drift stage exits 2. The primary bob-cli just docs-check passes on this workspace; this does not make the plugin docs gate failure intermittent.

---

\## CI failure

- **Node:** `bob-plugins npm run docs:check generated-drift duplicate metadata: capture-bullets-mirror-the-task-block.md`

The same deterministic YAML duplicate-key parse error occurs within the single generated-drift validation run, naming the same file and line; lint passes and the stage exits 2 rather than timing out or recovering.

## Notes

[2026-11-27T15:08:00Z · 1h4] Triage 2026-11-27: db5a70cc (fix(memory): repair drawer supersession frontmatter) merged the duplicate metadata keys; bob-docs gen --check reports generated contract content is up to date.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-qf: bob-plugins docs:check rejects duplicate metadata in capture-bullets memory frontmatter [closed]"]
```
