# Bead: bob-cli-15h — Keep cache restore loses collaborator roles and can let shared notes through the default pull

[Bead Pages](../README.md) / bob-cli-15h

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15g.cdx](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.bob-cli-15g.cdx/README.md) · **Size:** medium
**Created:** 2026-12-23 20:22:34 EST

## Description

Preserve the original role and share request evidence faithfully in local cache serialization for the pinned library. Invalidate cache generations that may already have lost it. Avoid guessing personal status on malformed or missing evidence, avoid logging collaborator identities, and verify a private control, pending share and established collaborator across repeated cache loads with an empty incremental response. Cover default pull classification and the adapter with synthetic fixtures only. Keep the server wire format unchanged.

---

\## Bug

- **Location:** `scripts/gkeep_adapter.py (save_state, connect, serialize_note), gkeepapi 0.17.1 TopLevelNode._load and save`

Offline with gkeepapi 0.17.1 (kiwiz/gkeepapi 1a94b25), create k = gkeepapi.Keep(), n = k.createNote("Example","Ordinary note"), n.collaborators.load([{"email":"peer@example.invalid","role":"W"}], []). A JSON round trip of k.dump() saves the top node with collaborators but no roleInfo. Restore that dictionary into a second Keep. len(n.collaborators) was 1 and len(second.get(n.id).collaborators) is 0. With roleInfo set from collaborators before restore I observed 1 again. No account or network required.

Bob derives shared from the length and skips shared notes by default. An unchanged shared note omitted from the next incremental response can be misclassified as personal. The observation concerns the offline cache path. No live note or account was tested.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-15h: Keep cache restore loses collaborator roles and can let shared notes through the default pull [open]"]
```
