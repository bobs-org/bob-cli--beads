# Bead: bob-cli-157 — capture\_clip pins concurrent\_saves\_all\_land\_whole runs out of its 2 s lock wait on a loaded machine

[Bead Pages](../README.md) / bob-cli-157

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13q.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 13:46:46 EST

## Description

Proposed by bob-cli-13q.1.10 (note 3), triaged by the bob-cli-13q.1 land agent. Root cause: twelve threads save twice each through one lock file, and the test uses the normal LOCK_TIMEOUT of 2 seconds (src/native/capture_clip/pins.rs:48), so a slow machine can use it up. The test checks that saves land whole, not how fast they are, so it can wait longer than the real command does.

---

\## Flake report

- **Test:** `bob_cli::native::capture_clip::pins::tests::concurrent_saves_all_land_whole`
- **Repro:** `cargo test -p bob-obsidian --lib concurrent_saves_all_land_whole`

Failed once in a full library run with athena above load 40: "saved clips are busy: Resource temporarily unavailable". Passed 15 of 15 alone and in two later full runs (bob-cli-13q.1.10), and in the full run of the land agent at 0ad02d157 under load 33.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-157: capture_clip pins concurrent_saves_all_land_whole runs out of its 2 s lock wait on a loaded machine [open]"]
```
