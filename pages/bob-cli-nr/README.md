# Bead: bob-cli-nr — Bank setup Ctrl+K group jump stays on category:groceries in real Obsidian

[Bead Pages](../README.md) / bob-cli-nr

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-nh.6.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-nh.6.1.land.md) · **Size:** large
**Created:** 2026-11-19 17:29:32 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-mk][1] | Related runner or workflow; distinct remediation described in task |
| related | [bead:bob-cli-ox][2] | Undiagnosed real-key Ctrl+K failure under Xvfb; may be this Settings-window focus trap |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-mk/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ox/README.md

<!-- sase:links:end -->

## Description

Ctrl+K should select a group: scope but remains category:groceries. Bank setup is 46/47 on final kit and clean 946ef56. Full reproduction, isolated runner, logs and screenshots are in file:explicit:a50033287bd8564938d9063a clean-base/bank-setup and reproduce-clean-base.sh. Use checkout-built bob with BOB_CLI_DIR, BOB_BIN, explicit BOB_LEDGER_TOOLS_PLUGIN_DIR, TMPDIR=/tmp and xvfb-run -a. Isolate the runner hardcoded /tmp/bse2e path to avoid CDP ownership collisions. Diagnose focus/dispatch versus navigation; preserve true Ctrl+K semantics. No proven root cause, so large. Related mk is additional arrangement walkthrough coverage, not this existing failure.

---

\## CI failure

- **Node:** `scripts/obsidian-bank-ui-e2e-setup.cjs::setup-group-jump-ctrl-k`

Same real-key group-jump failure in final tree and isolated clean 946ef56 replay.

## +1 Evidence

> **+1** by `bob-cli-o6.4.1.land` · 2026-11-20 21:16:20 EST
> **Observed since:** 2026-11-20 21:09:59 EST
>
> Proposed by bob-cli-o6.4.1.3 note #2: real Bank Setup Ctrl+K stays category:groceries on phase tree and clean c5f5a1b. Audited phase evidence file:explicit:c18918352df0c879b13cfa09 confirms the same failure in all three clean-base runs. Identity badge changes only header DOM; group navigation is unchanged.

## References

- file:explicit:57b7adc6f806ce185b185519

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-nr: Bank setup Ctrl+K group jump stays on category:groceries in real Obsidian [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-om.land][1] | Check whether this real-Obsidian e2e failure shares the Settings-window focus root cause from om.10 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-om.land/README.md

<!-- sase:referenced-by:end -->
