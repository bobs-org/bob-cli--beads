# Bead: bob-cli-l8 — album UI e2e self-test picks a stale workspace target/debug/bob without the albums subcommand over the installed bob

[Bead Pages](../README.md) / bob-cli-l8

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ky.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ky.land.md) · **Size:** small
**Created:** 2026-11-12 16:49:09 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-mk][1] | Same album UI e2e harness; its self-test can pick a stale workspace bob binary |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-mk/README.md

<!-- sase:links:end -->

## Description

\## What fails

Repo: bob-plugins (linked), master 6050124. Run inside a bob-cli SASE workspace's
linked checkout (`<ws>/sase/repos/linked/bob-plugins`):

\```
node --test scripts/test-obsidian-album-ui-e2e.cjs
not ok 1 - obsidian-album-ui-e2e --self-test
  Error: bob albums sync failed: status=2 stderr=error: unrecognized subcommand 'albums'
\```

\## Root cause (confirmed)

`findRealBob()` in `scripts/obsidian-album-ui-e2e.cjs` (~lines 81-125, added by
bob-cli-k3.7.1 in 1b8982c) walks up to the host bob-cli `Cargo.toml` and prefers the
host workspace's `target/debug/bob` / `target/release/bob` ahead of
`~/.cargo/bin/bob`. In the bob-cli_13 workspace that debug binary is a stale
Oct 15 build (`bob 0.1.0`) with no `albums` subcommand, while the installed
`~/.cargo/bin/bob` is `bob 0.5.0` and supports `bob albums`. The first executable
candidate wins without any capability check, so the self-test fails on whichever
workspace has an old debug build.

\## Fix direction

Probe each candidate (e.g. `<bin> albums --help` exit 0) before accepting it, or
prefer the newest candidate, and report the chosen binary and version in the
failure message. Keep `BOB_BIN` / `BOB_CLI_BIN` as explicit overrides.

\## Provenance

Proposed by bob-cli-ky.4 (note #2, agent bob-cli-ky.4--1) as a PROPOSED FOLLOW-UP;
reproduced and root-caused by the bob-cli-ky land agent on 2026-11-12.

---

\## CI failure

- **Node:** `scripts/test-obsidian-album-ui-e2e.cjs: obsidian-album-ui-e2e --self-test`

Deterministic: the harness always resolves the same stale debug binary first, which exits 2 on 'albums'; reproduced in isolation by two agents.

## +1 Evidence

> **+1** by `bob-cli-s9.15.1.8.1.5.land` · 2026-12-03 14:46:19 EST
> **Observed since:** 2026-12-03 14:39:10 EST
>
> Proposed by bob-cli-s9.15.1.8.1.5.4 note #2: test-ledger-tools-task-relate.cjs chose stale bob 0.5.0 through BOB_CLI_DIR when BOB_BIN was unset, failing bob task relate; fresh explicit BOB_BIN passed. Independent landing source audit on e8ec152d confirms resolveCheckoutBob at lines 384-394 accepts the first existing <BOB_CLI_DIR>/target/debug/bob without capability/freshness checking or Cargo target-directory resolution. Same unvalidated workspace-binary selection defect and remedy as this task, in an additional resolver. target/debug/bob is already gitignored and untracked, so no gitignore task or deletion is warranted. Include this test resolver when fixing selection; preserve explicit BOB_BIN. No new CDP run claimed.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-l8: album UI e2e self-test picks a stale workspace target/debug/bob without the albums subcommand over the installed bob [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-kr.4.1.land][1] | Recheck follow-up tracker state for kr.4.1 landing triage | 1 |
| read-by | [agent:bob-cli-ky.land][2] | Confirm status after timed-out update | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.5.land][3] | Check stale Bob binary proposal for a semantic duplicate | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kr.4.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ky.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.land/README.md

<!-- sase:referenced-by:end -->
