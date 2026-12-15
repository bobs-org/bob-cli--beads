# Bead: bob-cli-ty — Frontmatter-takeover home-card gesture runner still expects bare minus to open Properties

[Bead Pages](../README.md) / bob-cli-ty

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15.1.8.1.5.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.land/README.md) · **Size:** small
**Created:** 2026-12-03 14:46:32 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-qr][1] | Adjacent acceptance or grammar context; distinct failing node recorded in task description |
| related | [bead:bob-cli-sa][2] | Adjacent acceptance or grammar context; distinct failing node recorded in task description |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-qr/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sa/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-s9.15.1.8.1.5.2 note #4. Current 751dc496 twice 79/80; baseline 52934af1 75/76 (current adds four passing checks). Sole persistent failure: Timed out waiting for Area drawer opens on -. Lander inspected e8ec152d scripts/obsidian-frontmatter-takeover-e2e.cjs:1150-1164: it sends bare - then expects drawerOpen, sends - again to close, and next sends _. Closed bob-cli-sa changed Properties to -0, minus to arm the cabinet pick, and folds to --; home-card runner already migrated (bob-cli-qr note #1). This takeover gesture sequence was omitted and is deterministically stale. Update this node to the accepted -0/-- grammar and appropriate pick postconditions; keep settings lifecycle, ownership, drawer and fold assertions. Run the focused offline wrapper plus real takeover suite with validated BOB_BIN/short TMPDIR. Do not restore old product behavior. Size small: precise stale runner sequence; if real behavior remains wrong, diagnose instead of deleting checks. Related qr covers different home-card nodes, not this takeover node.

---

\## CI failure

- **Node:** `scripts/obsidian-frontmatter-takeover-e2e.cjs::home-card-gestures-live`

Identical sole timeout in two current runs and baseline; source still sends bare minus against the changed grammar.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ty: Frontmatter-takeover home-card gesture runner still expects bare minus to open Properties [ready]"]
```
