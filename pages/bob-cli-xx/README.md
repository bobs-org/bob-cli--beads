# Bead: bob-cli-xx — Show the commit-stamped bob version in Obsidian's Command Mode sheet

[Bead Pages](../README.md) / bob-cli-xx

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-xr.land` · **Size:** medium
**Created:** 2026-12-14 01:22:25 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-xr][1] | Epic that added the build stamp and listed this as a follow-up. |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-xr/README.md

<!-- sase:links:end -->

## Description

The header of Obsidian's Bob Command Mode sheet prints `bob <bob_version>` from the command catalog (bob-plugins `plugins/bob-command-mode/src/170-sheet.js`, `renderHeader`). `bob_version` is the crate version, so the sheet says `bob 0.9.0` for every commit after that release, while `bob --version` and the Mac capture panel now name the exact commit.

Proposed by bob-cli-xr.5 (note #3) and listed under "Follow-ups" in plan:202612/version_identity.md. Triaged by the bob-cli-xr land agent.

Scope:
- bob-cli: add one additive catalog field for the display version (for example `bob_display_version`), filled from the value `runner::display_version()` already holds. Keep `bob_version` as the release number; that epic deliberately left JSON `bob_version` fields alone.
- Check whether the new field belongs in the catalog fingerprint. Reinstalling another commit with the same commands should not fire catalog-changed work.
- bob-plugins: show the display version when present and fall back to `bob_version` for older bob.
- Keep private SHAs out of anything sent to third parties.

---

\## Feature proposal

An additive display-version field in the bob command catalog, shown in the Command Mode sheet header.

bob-cli-xr kept every JSON bob_version field unchanged and did not touch bob-plugins; its approved plan listed this as a follow-up.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xx: Show the commit-stamped bob version in Obsidian's Command Mode sheet [ready]"]
```
