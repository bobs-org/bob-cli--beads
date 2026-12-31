# Bead: bob-cli-1bg — Two bob-mac-capture docs checks at once share one bob-cli cache clone with no lock

[Bead Pages](../README.md) / bob-cli-1bg

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1ar.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1ar.1.land/README.md) · **Size:** small
**Created:** 2026-12-31 06:44:57 EST

## Description

bob-mac-capture's `Scripts/docs-check.sh` has no lock around its managed bob-cli cache clone
(`~/.cache/bob-mac-capture-docs/bob-cli`). Two workspaces that run `just docs-check` at once
refresh and build in that one tree, and the mounted Mac docs pages of one run can be linted by
the other.

Proposed by bob-cli-1ar.1.4 (note #1) and triaged by the bob-cli-1ar.1 land agent. The script on
master aff4a3d8 still takes no lock.

This is the race that bob-cli-zw fixed in bob-plugins. Fix 7af52d31 made its
`scripts/docs-check.sh` hold `$cache_root/docs-check.lock` (flock, with a mkdir fallback) across
the cache refresh and the build, and `scripts/test-docs-check.mjs` covers it. Port that lock to
the Mac script, only for the cache clone, and cover it in `Scripts/test_docs_scripts.py`.

bob-cli-12s changes the same lines of the same script (a separate build directory for the cache
clone), so doing both together avoids a conflict.

---

\## Bug

- **Location:** `bob-mac-capture Scripts/docs-check.sh (resolve_cli, refresh_cache and the just docs-check run)`

Run just docs-check in two bob-mac-capture workspaces at once, one of them with a docs page the other lacks. On 2026-12-31 one run failed lint with 'copied page is missing from expanded nav' for duplicate-task.md, a page only the bob-cli_14 workspace had. An unchanged rerun passed.

A docs check can fail, or pass, on another agent's pages, which costs a full rerun.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1bg: Two bob-mac-capture docs checks at once share one bob-cli cache clone with no lock [open]"]
```
