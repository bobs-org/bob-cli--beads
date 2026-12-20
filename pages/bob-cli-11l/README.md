# Bead: bob-cli-11l — Nested external Rust checkouts inherit the host repo's clippy.toml, so sase-core lint fails under bob-cli workspaces

[Bead Pages](../README.md) / bob-cli-11l

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-11d.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.land/README.md) · **Size:** medium
**Created:** 2026-12-20 15:18:17 EST

## Description

Proposed by bob-cli-11d.1 (note #4, PROPOSED FOLLOW-UP) and triaged by the bob-cli-11d land agent.

Agents open external repos under the host workspace (`<bob-cli workspace>/sase/repos/external/gh/sase-org/sase-core`). Clippy looks for `clippy.toml` in parent directories, so a nested sase-core checkout inherits bob-cli's `clippy.toml`. Its lint step then wrongly demands the Bob-only `TestEnvGuard` in unchanged `macro_catalog/tests/snippets.rs`, and `sase tool run check` fails in sase-core for reasons unrelated to the change. Pointing `CLIPPY_CONF_DIR` at a temporary empty `clippy.toml` restored standalone defaults, and the workspace lint step passed (bob-cli-11d.1 verified sase-core that way). Make nested external Rust checkouts lint with their own configuration. Options: sase-core's `scripts/check.sh` pins `CLIPPY_CONF_DIR` to its own root, or `sase repo open` / the external layout stops nesting under a host repo that ships a `clippy.toml`.

---

\## Bug

- **Location:** `sase-core scripts/check.sh clippy step / sase repo open external checkout layout under <host workspace>/sase/repos/external`

Open gh:sase-org/sase-core via sase repo open from a bob-cli workspace and run sase tool run check there: clippy reads bob-cli/clippy.toml and demands TestEnvGuard in crates/sase_core/src/macro_catalog/tests/snippets.rs; CLIPPY_CONF_DIR=<dir with empty clippy.toml> makes it pass

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11l: Nested external Rust checkouts inherit the host repo's clippy.toml, so sase-core lint fails under bob-cli workspaces [open]"]
```
