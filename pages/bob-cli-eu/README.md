# Bead: bob-cli-eu — Record decisions:obsidian-task-wikilinks-mirror-bob (why Obsidian (( mirrors bob rules in JS)

[Bead Pages](../README.md) / bob-cli-eu

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-eq.land` · **Size:** small
**Created:** 2026-10-30 21:26:03 EDT

## Description

Proposed by bob-cli-eq.1 note #1, and again by eq.2 note #2, eq.4 note #1, eq.5 note #1,
and eq.7 note #2. Routed by the bob-cli-eq land agent.

Epic bob-cli-eq (plan 202610/obsidian_task_wikilinks.md) auto-decided
`decision_record = no`, so no phase wrote this strand. The decision required a
PROPOSED FOLLOW-UP for the skipped memory change. This task carries it so Bryan can
decide whether to record it.

The record the plan drafted, in its `decision_record` block:

- **Applies to:** bob-plugins and bob-cli.
- **Claim:** Obsidian `((` mirrors bob's `wikilink_task` pool, order, link-target, and
  guard rules in plugin JS. Both repos assert the same fixture: bob-cli's
  `tests/fixtures/task_wikilinks/vectors.json`, mirrored verbatim to bob-plugins'
  `scripts/fixtures/task_wikilinks/vectors.json` and pinned there by sha256. The plugin
  never spawns `bob` for this.
- **Why:**
  - mobile Obsidian cannot spawn processes;
  - bob reads disk, so it would miss the unsaved note being typed in;
  - opens must be instant, and the e7 measurement put a spawn at about 0.6 s and 1.8 MB
    of JSON per open;
  - plugins already mirror bob's rules in JS, pinned by shared vectors (nav DK1–DK8).

  Rejected alternatives: a `bob` subprocess, and an inline `EditorSuggest`.
- **Cost:** two implementations, kept in step by the vectors.
- **Reopens when:** the plugins gain an in-process bob library, or the vectors keep
  drifting.
- **Evidence:** the plan; bob-cli commit ebd74b7b; bob-plugins commits 9dd0374 and
  4ef761a.

eq.6 note #1 proposed a separate record for Pomodoro-mode `((` behavior. The land agent
folded it in here instead of filing it separately. That behavior already follows
decisions:capture-link-drops-blocking-deps and decisions:task-lanes-are-sticky. Mention
it in this record only if Bryan wants it.

Write the strand only with Bryan's explicit approval, through /sase_memory_write, then
run `sase memory init`.

---

\## Memory update

- **Path:** `decisions/obsidian-task-wikilinks-mirror-bob.md`

Add a new accepted decisions strand stating that Obsidian (( mirrors bob's wikilink_task pool, order, link-target, and guard rules in plugin JS, pinned by the shared vectors.json fixture, never spawning bob. Give the why (mobile, unsaved buffers, instant opens, plugin precedent), the cost, the reopen triggers, and the evidence commits, as drafted in the description.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-eu: Record decisions:obsidian-task-wikilinks-mirror-bob (why Obsidian (( mirrors bob rules in JS) [ready]"]
```
