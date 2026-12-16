# Bead: bob-cli-zb — Restore word-budget headroom in bob-plugins bob-ledger-tools.md (6000/6000), task-status-cycler.md (5973), and develop/plugin-apis.md (8303/8000)

[Bead Pages](../README.md) / bob-cli-zb

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-z1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.land/README.md) · **Size:** small
**Created:** 2026-12-15 21:41:58 EST

## Description

Proposed by bob-cli-z1.4 (note #3) and bob-cli-z1.7 (note #3), triaged and measured by the bob-cli-z1 land agent.

---

\## Feature proposal

Repo: bob-plugins (linked). Restore editing headroom on three plugin docs pages. Counts are `bob_docs.markdown.count_words` on bob-plugins master b1150904:
- docs/bob-ledger-tools.md: 6000/6000 (reference cap). The bob-cli-z1.4 req date-mark docs touched it last.
- docs/task-status-cycler.md: 5973/6000. bob-cli-z1.6/z1.7 o/O req stamps and Ctrl+] translation; per bob-cli-z1.7 note #3 it tripped `npm run docs:check` until trimmed.
- docs/develop/plugin-apis.md: 8303 against the 8000-word develop warning budget. It was already over before bob-cli-z1.4 added the reqInstants row (z1.4 note #3); bob-cli-ob trimmed it earlier.

Target at least 300 words of headroom on each reference page and bring plugin-apis.md under its warning budget. Prefer moving a self-contained family onto its own linked page over cutting prose. Keep every heading anchor other pages link to, or update the links. Then run `npm run docs:gen`, `npm run docs:check` (which runs bob-cli docs-check), and `bob plugins sync`. bob-navigation-hotkeys.md (5998/6000) is already tracked by bob-cli-rs.


Each bob-cli-z1 phase documented its feature under the caps and passed its docs gate, so this is maintenance headroom, not a broken gate. Restructuring whole reference pages spans plugin families the epic does not own.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-zb: Restore word-budget headroom in bob-plugins bob-ledger-tools.md (6000/6000), task-status-cycler.md (5973), and develop/plugin-apis.md (8303/8000) [open]"]
```
