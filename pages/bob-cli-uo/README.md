# Bead: bob-cli-uo — Fix obsidian-perf idle duration boundary test

[Bead Pages](../README.md) / bob-cli-uo

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-uj.land` · **Size:** small
**Created:** 2026-12-05 16:38:29 EST · **Closed:** 2026-12-06 12:41:35 EST

## Description

\## Bug

- **Location:** `scripts/test-obsidian-perf.cjs`, CLI options duration loop

`npm run test:unit` fails at the duration test because it expects `perf.parseArgs(["-v", "/vault", "-i", "120001"])` to throw. `scripts/obsidian-perf.cjs` currently allows finite positive idle durations up to 300000 ms, so 120001 is valid. Update the rejected-value vectors to match the parser limit or restore the intended limit and document it.

---

\## Bug

- **Location:** `scripts/test-obsidian-perf.cjs CLI options duration loop`

Run npm run test:unit in bob-plugins; test "CLI options have aliases, sorted help, and the full scenario matrix is default" fails at its expected exception for -i 120001.

The plugin unit suite exits nonzero on a deterministic stale assertion.

## Notes

[2026-12-06T12:57:13Z · bob-cli-uk.land] Status check from the bob-cli-uk lander: on bob-plugins 189250b9 the duration loop passes (node --test scripts/test-obsidian-perf.cjs: 71 pass, 0 fail). 1a0ef775 moved the rejected vector to 300001, which appears to fix this bead.

[2026-12-06T17:41:35Z · bob-cli-s9.19.7.3.1.land] Verified fixed by this epic commit 1a0ef775: rejected duration vector is 300001 and 300000 is explicitly accepted. On bob-plugins dcfbc0da, all 181 focused tests including test-obsidian-perf.cjs pass. The parser cap remains 300000; no additional code change is needed.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-uo: Fix obsidian-perf idle duration boundary test [closed]"]
```
