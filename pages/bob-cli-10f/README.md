# Bead: bob-cli-10f — bob-plugins task-tags parity test times out at 300 s when its in-test cargo run competes with a concurrent or cold bob-cli build

[Bead Pages](../README.md) / bob-cli-10f

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-105.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.land/README.md) · **Size:** small
**Created:** 2026-12-17 00:08:05 EST

## Description

Proposed by bob-cli-105.11 (note #2) and reproduced by the bob-cli-105 land agent.

---

\## Flake report

- **Test:** `scripts/test-ledger-tools-task-tags.cjs::the_fallback_fixture_matches_bob-cli_output_for_the_five-reserved_config`
- **Repro:** `cd bob-plugins && (cd $BOB_CLI_DIR && cargo clean -p bob-obsidian) ; npm test   # or run npm test while just check compiles bob-cli`

`scripts/test-ledger-tools-task-tags.cjs:179` runs `execFileSync("cargo", ["run", "-q", "--", "tags", "-f", "json"], { cwd: BOB_CLI_DIR, timeout: 300000 })` inside the bob-plugins unit suite. When the bob-cli build is cold, or another cargo process holds the same target/build-directory lock, the spawn exceeds 300 s and the test fails with an ETIMEDOUT/timeout.

Observations on unchanged trees:
- bob-cli-105.11 (note #2) saw `spawnSync cargo ETIMEDOUT` in a slow workspace.
- bob-cli-105 landing: a full `npm test` on bob-plugins bff5d71e, run while `just check` compiled bob-cli in the same workspace, failed this test at 300117.9 ms. Rerun alone on the same tree minutes later, with bob-cli already built: 15/15 pass in 2.5 s.

Fail rate: deterministic under a concurrent or cold bob-cli build, passes with a warm build. It fails in parallel runs, not in serial ones.

Likely fix: stop compiling bob-cli from inside a unit test. Either run a prebuilt `bob` binary (honor something like `BOB_CLI_BIN`, or `target/debug/bob` when fresh), or move this parity check to the cross-repo gate (`npm run docs:check` / validate) that already builds bob-cli once, or skip it with a clear message when no prebuilt binary is available.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10f: bob-plugins task-tags parity test times out at 300 s when its in-test cargo run competes with a concurrent or cold bob-cli build [open]"]
```
