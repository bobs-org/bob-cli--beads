# Bead: bob-cli-xr.2 — Stamp bob --version with the built commit

[Bead Pages](../README.md) / [bob-cli-xr](README.md) / bob-cli-xr.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.97.plan` · **Assignee:** `bob-cli-xr.2` · **Size:** medium
**Created:** 2026-12-13 15:54:42 EST · **Closed:** 2026-12-13 17:33:05 EST
**Plan:** [202612/version\_identity.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/version_identity.md)

## Description

cli-stamp: add scripts/build-version, stamp just install and release binaries through BOB_BUILD_VERSION, and update tests and docs.

## Notes

[2026-12-13T21:49:59Z · bob-cli-xr.2] Verified locally: scripts/build-version (SHA_LEN=7, always exit 0) plus 20 grammar tests in just check-scripts; BOB_BUILD_VERSION option_env only in src/main.rs with empty-as-absent and +unstamped fallback; runner OnceLock for clap .version(); just install stamps beside RUSTC_WRAPPER= and warns if checkout moved; release-binaries.yml stamps via GITHUB_ENV before upload and checks target/${TARGET}/release/bob, skipping when the script is missing; contract tests pin stamp-before-upload; help.rs derives expected --version from the same option_env rule; docs in releases.md and install guides; BOB_BUILD_VERSION in environment_ignore.yml (compile-time rustc env). Temp cargo install showed stamp-only bin rebuild (~1.4s). rustfmt, workspace clippy, just check-scripts, just check-release-tools, and just docs-check passed. epic-symbols: none leftover. just check pending via prepared host completion.

[2026-12-13T22:33:05Z · bob-cli-xr.2--1] Closed by explicit `sase stitch create -B close` after create_commit landed 82520925 ("feat(cli): name the built commit in bob --version"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-xr.2` if more work remains.

## Dependencies

- **Depends on:** [bob-cli-xr.1](bob-cli-xr.1.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-xr.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-xr.2.md) | [bob-cli-xr.2](bob-cli-xr.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`8252092`](https://github.com/bobs-org/bob-cli/commit/82520925f3a2f3b582f840575833a8adc3063a9f) | feat(cli): name the built commit in bob --version | [bob-cli-xr.2](bob-cli-xr.2.md) | 2026-12-13 17:32:36 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xr.2--1][1] | Need phase status, notes, and whether work already landed | 1 |
| read-by | [agent:bob-cli-xr.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xr.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xr.land/README.md

<!-- sase:referenced-by:end -->
