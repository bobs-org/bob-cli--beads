# Bead: bob-cli-14e — Deduplicate mixed-case missing block warnings on case-insensitive macOS

[Bead Pages](../README.md) / bob-cli-14e

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-13b.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13b.land/README.md) · **Size:** medium
**Created:** 2026-12-23 07:31:23 EST

## Description

Mac run 51271492978 job 158380249379 at 1870c8747 had 11,027 passes and this single failure. The draft mentions [[sase_bob#^nope]] and [[Sase_Bob#^NOPE]]. The latter produces a second warning. In src/native/capture/unresolved_links.rs a successful metadata lookup retains the typed path, and reported uses that path plus the lowercased ID. The missing-note path alone is normalized. This survives 8a504cafa. Use a stable resolved note identity, preserve the first spelling and warning order, and keep distinct notes distinguishable on case-sensitive filesystems. Verify the existing test on macOS and add portable coverage. Original epic bob-cli-134.1 is closed.

---

\## CI failure

- **Node:** `native::capture::tests::unresolved_links::each_target_and_id_is_reported_once_in_draft_order`

Case-insensitive metadata accepts both spellings as one file but the set compares two distinct PathBuf strings. The resulting fourth warning follows from the same input without a timing dependency.

## References

- file:explicit:002e2194a767bd5691760aa7

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-14e: Deduplicate mixed-case missing block warnings on case-insensitive macOS [open]"]
```
