# Bead: bob-cli-nq — Album UI e2e schema-field-jump-ctrl-j leaves the field selection unchanged

[Bead Pages](../README.md) / bob-cli-nq

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-nh.6.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-nh.6.1.land.md) · **Size:** large
**Created:** 2026-11-19 17:29:22 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ox][1] | Undiagnosed real-key Ctrl+J failure under Xvfb; may be this Settings-window focus trap |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ox/README.md

<!-- sase:links:end -->

## Description

Real athena Obsidian fails Stats Ctrl+J -> stats (field 1 field:status; real key moved=false) on unchanged pre-kit 36d4801 and every kit phase. Repro: BOB_BIN=<checkout-built bob-cli 5b4c2636 debug bob> TMPDIR=/tmp/<short> xvfb-run -a node scripts/obsidian-album-ui-e2e.cjs -e /snap/obsidian/current/app/obsidian. Ownership final 120/121, same sole album failure in chrome report file:explicit:57b7adc6f806ce185b185519. Determine whether real event dispatch/focus or product navigation is wrong; preserve the real Ctrl+J assertion and field-selection semantics. Root cause is not established, so large size requires diagnosis/planning.

---

\## CI failure

- **Node:** `scripts/obsidian-album-ui-e2e.cjs::schema-field-jump-ctrl-j`

Identical named assertion on clean pre-kit source and final ownership, host, and chrome runs.

## +1 Evidence

> **+1** by `bob-cli-o6.4.1.land` · 2026-11-20 21:15:57 EST
> **Observed since:** 2026-11-20 21:09:59 EST
>
> Proposed by bob-cli-o6.4.1.1 note #1 and bob-cli-o6.4.1.3 note #2: real schema-field-jump-ctrl-j still reports real key moved=false on athena, identical on clean c5f5a1b/origin master. Lander reviewed report file:explicit:5911d19e7c9aae058cbad08d (129/130, sole failure) and phase clean-base comparison file:explicit:c18918352df0c879b13cfa09. Attributed independent phase evidence; no new CDP failure claimed by lander.

> **+1** by `bob-cli-oj.land` · 2026-11-21 20:50:54 EST
> **Observed since:** 2026-11-21 20:16:47 EST
>
> bob-cli-oj.land 2026-11-21: reproduced on clean bob-plugins 28d76fd (stashed tree) and with the 242e YAML Done placement fix, same detail both times: schema-field-jump-ctrl-j 'Stats Ctrl+J -> stats (field 1 field:status; real key moved=false)'; album UI e2e 129/130 under xvfb with real debug bob from bob-cli c05deef2. The schema-yaml-done-mounted/blocked/repair checks pass.

## References

- file:explicit:5366ba3f1c91e381b416eb0b

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-nq: Album UI e2e schema-field-jump-ctrl-j leaves the field selection unchanged [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-nh.7.1.4][1] | Confirm which open beads already track the bank and album acceptance failures that reproduce on base | 1 |
| read-by | [agent:bob-cli-oj.land][2] | Check whether it already tracks a bob-cli-oj follow-up before corroborating | 1 |
| read-by | [agent:bob-cli-om.land][3] | Check whether this real-Obsidian e2e failure shares the Settings-window focus root cause from om.10 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nh.7.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-oj.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-om.land/README.md

<!-- sase:referenced-by:end -->
