# Bead: bob-cli-17a — Check the syntax of bob-plugins fragments without one Node process per fragment

[Bead Pages](../README.md) / bob-cli-17a

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16l.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-16l.1.land.md) · **Size:** small
**Created:** 2026-12-25 19:26:28 EST · **Closed:** 2026-12-29 17:34:41 EST

## Description

Proposed by bob-cli-16l.1.6 (note #3); measured and triaged by the bob-cli-16l.1 land agent on 2026-12-25, bob-cli 96d30e761 and bob-plugins a84da0da. The epic did not cause it.

Root cause: `syntaxCheck` in `scripts/build-plugins.mjs` runs `node --check` through `execFileSync` for each of 1,592 fragments, one after another.

---

\## Feature proposal

`node scripts/build-plugins.mjs --check` took 84 s on a fairly quiet apollo on 2026-12-25, and 140 to 155 s for the phase. Check the fragments in one process (`vm.Script`, or a parser that the repo already has) or a few at a time, and keep the message that names the fragment and line.

It is build tooling. The epic only used it.

## +1 Evidence

> **+1** by `bob-cli-17p.1.land` · 2026-12-26 15:30:40 EST
> **Observed since:** 2026-12-26 13:16:04 EST
>
> bob-cli-17p.1.2 (note 5) reported it independently: about 2 minutes on a busy host for about 1,600 fragments, and no way to build a single plugin. The landing measured 148 s for build:check on apollo beside a unit run, 2026-12-26.

> **+1** by `bob-cli-1ai` · 2026-12-29 15:22:41 EST
> **Observed since:** 2026-12-29 15:00:51 EST
>
> Independent measurement for bob-cli-1ai on Bryan's Mac, bob-plugins 4dfe15f5, load about 11: node --check took 80 ms per fragment over a 120-file sample, so about 133 s for all 1,664. Compiling all 1,664 with vm.Script in one process took 1.34 s, and every fragment parsed.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-17a: Check the syntax of bob-plugins fragments without one Node process per fragment [closed]"]
```

## Runs

- [bob-cli-1ak](../bob-cli-1ak/README.md) ✓ done · 2026-12-29

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-17p.1.land][1] | Check duplicate of the 17p.1.2 build-time follow-up | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.land/README.md

<!-- sase:referenced-by:end -->
