# Bead: bob-cli-17a — Check the syntax of bob-plugins fragments without one Node process per fragment

[Bead Pages](../README.md) / bob-cli-17a

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16l.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.land/README.md) · **Size:** small
**Created:** 2026-12-25 19:26:28 EST

## Description

Proposed by bob-cli-16l.1.6 (note #3); measured and triaged by the bob-cli-16l.1 land agent on 2026-12-25, bob-cli 96d30e761 and bob-plugins a84da0da. The epic did not cause it.

Root cause: `syntaxCheck` in `scripts/build-plugins.mjs` runs `node --check` through `execFileSync` for each of 1,592 fragments, one after another.

---

\## Feature proposal

`node scripts/build-plugins.mjs --check` took 84 s on a fairly quiet apollo on 2026-12-25, and 140 to 155 s for the phase. Check the fragments in one process (`vm.Script`, or a parser that the repo already has) or a few at a time, and keep the message that names the fragment and line.

It is build tooling. The epic only used it.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-17a: Check the syntax of bob-plugins fragments without one Node process per fragment [open]"]
```
