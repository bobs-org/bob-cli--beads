# Bead: bob-cli-12o — SASE prepared completion wants Python check stages from bob-cli, so a green just check ends in recovery

[Bead Pages](../README.md) / bob-cli-12o

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-11x.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.land/README.md) · **Size:** large
**Created:** 2026-12-22 06:31:09 EST

## Description

SASE's prepared completion never lands a bob-cli turn after a green `just check`. It
asks the check for five Python stages, `formatting`, `ruff`, `mypy`, `validation` and
`scoped_tests`, which a Rust `just check` never reports. The host then starts a recovery
turn instead of committing.

Evidence from agent bob-cli-11x.6 on 2026-12-21:

- ToolRun `e62cc965ce779e2205d9a3a8dfe0391e` (monitor `eh89pmjvk8hf`): `just check`
  exited 0 after 9 m 16 s.
- Its `host_completion_receipt.json` (agent run `20261221181357`): `status: "recovery"`,
  with the reasons `missing_required_stage:formatting`, `:ruff`, `:mypy`, `:validation`
  and `:scoped_tests`.

bob-cli declares the tool in `sase/sase.yml` as `check` with `stages: run_silent`, which
its comment says is what prepared completion requires. The required list looks like
SASE's own check stages applied to every project. That is a guess: SASE's source was not
read.

A fix would take the required stages from the project's own tool, or accept an exit code
of 0 when the project declares none.

Proposed by bob-cli-11x.6 (note #1). The bob-cli-11x land agent read the receipt and
found no existing bead.

---

\## Bug

- **Location:** `SASE host completion (required check stages) with bob-cli sase/sase.yml tools.check`

In bob-cli, start 'just check' through sase monitor with a prepared completion. When it exits 0, host_completion_receipt.json reads status recovery with missing_required_stage reasons.

A finished phase needs another agent turn to commit work whose check already passed.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-12o: SASE prepared completion wants Python check stages from bob-cli, so a green just check ends in recovery [open]"]
```
