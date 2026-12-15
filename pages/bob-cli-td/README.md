# Bead: bob-cli-td — Title-block surface-embed-record intermittently misses its rendered record

[Bead Pages](../README.md) / bob-cli-td

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15.1.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md) · **Size:** medium
**Created:** 2026-12-02 17:45:52 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-tw][1] | Adjacent acceptance or grammar context; distinct failing node recorded in task description |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tw/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-s9.15.1.8.1.2 note #2. Base 52934af1 passed 65/65 title-block checks; current cdba25d6 failed 64/65 at surface-embed-record and passed on retry. No title-block product change was made in that phase. Lander reviewed the note and runner but did not launch a fresh CDP run. Reproduce in isolated real Obsidian, retain the failed/successful readiness observations, and replace any proven brittle wait with an explicit render postcondition; do not mask a real ownership failure. Size medium: one bounded runner assertion/timing investigation. Related record-walk startup flake bob-cli-ov has a different failing path.

---

\## Flake report

- **Test:** `scripts/obsidian-title-block-e2e.cjs::surface-embed-record`
- **Repro:** `xvfb-run -a node scripts/obsidian-title-block-e2e.cjs`

Phase bob-cli-s9.15.1.8.1.2 reports one 64/65 run followed by PASS on retry, with no title-block edit; baseline was 65/65. Runs were sequential. Raw logs were not published.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-td: Title-block surface-embed-record intermittently misses its rendered record [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.8.1.5.land][1] | Exclude intermittent title-block embed failure as duplicate of deterministic record-card timeout | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.land][2] | Confirm the prior lander's follow-up dispositions for bob-cli-s9.15.1.8.1 still hold | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md

<!-- sase:referenced-by:end -->
