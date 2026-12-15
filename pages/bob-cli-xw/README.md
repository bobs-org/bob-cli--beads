# Bead: bob-cli-xw — Name the commit in registry installs of bob from .cargo\_vcs\_info.json before the first crates.io publish

[Bead Pages](../README.md) / bob-cli-xw

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-xr.land` · **Size:** medium
**Created:** 2026-12-14 01:22:17 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-xr][1] | Epic that added the build stamp and listed this as a follow-up. |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-xr/README.md

<!-- sase:links:end -->

## Description

`bob --version` names its build through `BOB_BUILD_VERSION`, which only `just install` and the release-binaries job set. A `cargo install bob-obsidian` from crates.io would set nothing, so every registry install would print `bob X.Y.Z+unstamped`. Bob Mac Capture shows `+unstamped` in orange as a warning, so a normal supported install would look wrong.

Do this before Bryan's first live crates.io publish.

Proposed by bob-cli-xr.5 (note #1) and listed under "Follow-ups" in plan:202612/version_identity.md. Triaged by the bob-cli-xr land agent.

Constraints from that epic:
- `cargo package` writes `.cargo_vcs_info.json` (commit SHA, and `dirty` when true) into the published crate. Read only that file. Never run git from a build script.
- Keep ordinary rebuilds cheap. The stamp is read with `option_env!` only in `src/main.rs` because a git-aware `build.rs` was measured at about 49 s per commit against about 1 s now. In a checkout the file does not exist, so the script must emit nothing there and must not make the library rebuild.
- An explicit `BOB_BUILD_VERSION` still wins.
- Decide what a clean registry build prints. The release train publishes from the tag, so the bare `X.Y.Z` that release archives print is probably right.
- Update the forms table in `docs/reference/releases.md` and `scripts/dev/bob-host-currency` only if the grammar changes. Check the crate's `include` list in Cargo.toml so the build script ships.

---

\## Feature proposal

A build.rs that reads only .cargo_vcs_info.json, so a registry install of bob prints a real version instead of +unstamped.

The crate is not on crates.io yet, and the approved bob-cli-xr plan listed this as a follow-up, not part of the epic.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xw: Name the commit in registry installs of bob from .cargo_vcs_info.json before the first crates.io publish [ready]"]
```
