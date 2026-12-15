# Bead: bob-cli-ou — record-card e2e markdown-neutral case races Ledger's auto bob projects sync

[Bead Pages](../README.md) / bob-cli-ou

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-oj.5.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-oj.5.1.land.md) · **Size:** small
**Created:** 2026-11-21 16:10:55 EST

## Description

Proposed by bob-cli-oj.5.1.4 (note #2, PROPOSED FOLLOW-UP) and triaged by the bob-cli-oj.5.1 land agent. Not caused by the group-rail epic.

In one run of `scripts/obsidian-record-card-e2e.cjs` (report file:explicit:39b045d399ea333ad0ffd879), the case `render-fold-collapse-and-navigation-are-markdown-neutral` failed. The scratch vault got the commit `projects: sync lifecycles and catalogs (1 notes)`, which added a `## Projects` catalog to body.md inside the case's passive window, right after the suite edited a record's type/parent. Ledger's fingerprint-driven auto `bob projects sync` raced the Markdown-neutral assertion. Reruns on the same tree and on base 7b44b29 passed 180/180.

Fix: pre-seed the fixture's catalog, or hold projects auto-sync during the passive window, so the byte-neutral check only sees the card's own writes.

---

\## Flake report

- **Test:** `scripts/obsidian-record-card-e2e.cjs::render-fold-collapse-and-navigation-are-markdown-neutral`
- **Repro:** `xvfb-run -a node scripts/obsidian-record-card-e2e.cjs`

1 failure in 3+ runs on the same group-rail tree; reruns and pre-epic base 7b44b29 passed 180/180. Cause seen in the scratch vault git log: an auto 'projects: sync lifecycles and catalogs' commit inside the passive window.

## References

- file:explicit:39b045d399ea333ad0ffd879

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ou: record-card e2e markdown-neutral case races Ledger's auto bob projects sync [ready]"]
```
