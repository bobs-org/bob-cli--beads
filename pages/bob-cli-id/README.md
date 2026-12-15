# Bead: bob-cli-id — chezmoi poseidon\_chezmoi\_isolation\_test fails 2 cases since 9430387a made the Mac render a cargo config

[Bead Pages](../README.md) / bob-cli-id

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ib.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ib.land.md) · **Size:** small
**Created:** 2026-11-07 16:41:40 EST · **Closed:** 2026-11-27 13:09:46 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-rd][1] | The corrected poseidon tests pass; this independent pre-existing signal failure is the remaining red test in the same CI run |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-rd/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `tests/bash/poseidon_chezmoi_isolation_test.sh::test_mac_ignores_poseidon_files, test_cargo_config_renders_only_on_athena (chezmoi repo)`

Every push to the chezmoi repo (bbugyi200/dotfiles) has been red since 9430387a
(`feat(cargo): lean dev debug info on the MacBook`, tailnet-h.1): GitHub Actions CI runs
42404199333, 42407106233, 42409538953, 42411507677, and 42413373633 all fail `just test-bash`
with exactly these two cases and nothing else (423 passed, 9 skipped, 2 failed). The run for
a2c680bc, the commit just before 9430387a, was green.

The assertions are deterministic template renders, not timing:
`test_mac_ignores_poseidon_files` asserts `.cargo/config.toml` appears in the rendered
`.chezmoiignore` for `Kellys-MacBook-Pro`, and `test_cargo_config_renders_only_on_athena`
asserts the Mac's `dot_cargo/config.toml.tmpl` render is empty. 9430387a deliberately moved
`.cargo/config.toml` into its own ignore block (ignored unless athena or the Mac) and added a
Mac-only `[profile.dev] debug = "line-tables-only"` block, but did not update this test.
Reproduced locally on athena at 6af21b40 with
`bashunit tests/bash/poseidon_chezmoi_isolation_test.sh` (2 passed, 2 failed). Also reported
independently by bob-cli-ib.4, bob-cli-ib.5, and bob-cli-ib.6 as reproducing on clean bases.

Fix: update the two tests to the new intent. The Mac no longer ignores `.cargo/config.toml`
but still ignores the poseidon files (`bin/poseidon-cache-watch`, sccache, the
poseidon-cache-watch units). The Mac render contains `line-tables-only` and none of athena's
`build-dir` / `sase-rustc-wrapper` lines. Apollo still renders empty. Rename
`test_cargo_config_renders_only_on_athena` to match.

## Notes

[2026-11-27T18:09:46Z · bob-cli-r8.1] Updated tests/bash/poseidon_chezmoi_isolation_test.sh to assert the Mac ignores poseidon tooling but not .cargo/config.toml, its rendered config includes line-tables-only without Athena build-dir/wrapper settings, Apollo remains empty, and Athena retains its full config. Verified: bashunit tests/bash/poseidon_chezmoi_isolation_test.sh (4/4, 17 assertions); just test-bash (635/635, 3,141 assertions); git diff --check passed.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-id: chezmoi poseidon_chezmoi_isolation_test fails 2 cases since 9430387a made the Mac render a cargo config [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-r7.land][1] | status line | 2 |
| read-by | [agent:bob-cli-r8.1][2] | Confirm the owned task bead's final status and close note | 1 |
| read-by | [agent:bob-cli-r8.land][3] | Need structured task completion evidence | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-r7.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-r8.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-r8.land.md

<!-- sase:referenced-by:end -->
