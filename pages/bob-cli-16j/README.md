# Bead: bob-cli-16j — Agent pages cannot publish after a project's GitHub repo is renamed

[Bead Pages](../README.md) / bob-cli-16j

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15w--2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15w.md) · **Size:** large
**Created:** 2026-12-25 07:47:20 EST

## Description

Root cause: every published owner manifest and hood snapshot in an agents sidecar records its project as `{key, name}`. `read_owner_manifest` (`src/sase/agents_sync/v2_manifest_io.py`) raises "owner manifest project identity does not match" when that pair differs from the current project. `publication_validation.py` also requires each snapshot to match its manifest.

Renaming a GitHub repo needs a new SASE project, because the project key is built from `owner/repo`. The renamed agents sidecar then holds manifests for the old key, and nothing can move them to the new one. `sase agent sync --check` reports no error, so the problem only appears when a page is published. The earlier `bob-sase` to `sase-bob` rename did not show it because that project has no agents sidecar.

Found while renaming a private project under `bob-cli-15w`. Two machines' manifests are affected, with 71 and 42 hoods.

Wanted: a report-then-apply repair, in the style of `sase agent sync --repair-manifest`, that moves one owner's manifest and snapshots from a named old project identity to the current one. It should recompute digests, keep run content byte for byte, touch only the current owner's subtree, and then let stopped publication requests be retried. `sase agent sync --check` should report the mismatch.

---

\## Bug

- **Location:** `src/sase/agents_sync/v2_manifest_io.py read_owner_manifest`

Register a project under a new key whose agents sidecar was published under an old key, then call read_owner_manifest with the new V2ProjectIdentity. It raises AgentsSyncFormatError: owner manifest project identity does not match.

Every agent in the renamed project finishes without a published page, on every machine that published before the rename. Commits still succeed.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-16j: Agent pages cannot publish after a project's GitHub repo is renamed [open]"]
```
