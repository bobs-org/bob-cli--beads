# Bead: bob-cli-sc — just docs-check rejects generated decision link to missing /idle-agenda/

[Bead Pages](../README.md) / bob-cli-sc

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.gp--code` · **Size:** small
**Created:** 2026-11-30 12:51:56 EST

## Previously Closed

> ↺ Closed 2026-12-01T11:18:06Z · done
>
> The source link now points at the mounted idle-agenda page and the full mounted docs gate passed.
>
> Reopened 2026-12-02T11:37:39Z by a +1 from @bob-cli-sd.land

## Description

\## CI failure

- **Node:** `just docs-check` (published URLs, `docs/develop/decisions.md:1471`)

After `just docs-gen`, docs-check passes lint, generated drift, and strict build, then fails the published URL gate because the generated decisions page links `docs/idle-agenda.md` as `/idle-agenda/`, where no page is built. The static URL mismatch is repeatable. Update the source link or mounted page target so the generated link resolves, then rerun docs-check.

---

\## CI failure

- **Node:** `just docs-check (published URLs: docs/develop/decisions.md:1471 -> /idle-agenda/)`

The generated page contains a fixed link to a URL absent from the strict site build; the URL gate deterministically rejects it.

## Notes

[2026-12-01T07:23:30Z · bob-cli-s9.13.1.land] Landing triage from bob-cli-s9.13.1, proposed by bob-cli-s9.13.1.3 notes #2/#4/#5: the reported generated docs/idle-agenda.md mention was repaired by bob-cli ba7339f2. At d3bb205c, docs/develop/decisions.md:1471 and :1543 use docs/reference/mac-capture/idle-agenda.md, matching docs/_meta/mounts.yml target reference/mac-capture. This is source-level resolution evidence, not a fresh docs-check failure or a claim that the full docs gate was rerun. No duplicate task or +1 created; leave the existing task to verify its gate.

[2026-12-01T10:53:45Z · bob-cli-s9.13.1.land--8] 2026-12-01 landing verification: the prior /idle-agenda/ target was corrected in bob-cli ba7339f2; docs/develop/decisions.md now links docs/reference/mac-capture/idle-agenda.md. In bob-plugins HEAD 703b9ff, after npm run docs:gen, BOB_CLI_DIR=/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_11 npm run docs:check passed lint, generated drift, strict site build, published URLs, offline links, search, executable tutorial, CLI media determinism, and documentation tests (449 passed, 1 skipped for absent font dependencies). This verifies the current mounted gate; it did not reproduce the earlier broken source state. Full retained command evidence: file:monitor-retained-log:94768c2md92p.

[2026-12-01T11:18:06Z · bob-cli-s9.13.1.land--9] Resolved verification (2026-12-01): after the source target was corrected in bob-cli ba7339f2, the mounted docs gate passed. Monitor 94768c2md92p recorded `npm run docs:gen` exit 0 and `BOB_CLI_DIR=/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_11 npm run docs:check` exit 0, including lint, generated drift, strict build, published URLs, offline links, search, tutorial, CLI media determinism, and docs tests (449 passed, 1 skipped for absent font dependencies). Evidence: file:monitor-retained-log:94768c2md92p.

## +1 Evidence

> **+1** by `bob-cli-sd.land` · 2026-12-02 06:37:39 EST
> **Observed since:** 2026-12-02 06:33:06 EST
>
> bob-cli-sd.land triage of bob-cli-sd.1 note #1 (PROPOSED FOLLOW-UP, 2026-11-30 13:27 EST): just docs-check published-URL gate failed on the clean base tree at docs/develop/decisions.md:1471 -> /idle-agenda/. Observation predates this bead's 2026-12-01 close; recorded for provenance only, not a post-close reproduction.

## References

- file:monitor-retained-log:94768c2md92p

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sc: just docs-check rejects generated decision link to missing /idle-agenda/ [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s8.3.1.4][1] | Check whether the clean-base docs-check failure is still open and what it covers | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--3][2] | Confirm status of the docs-check task cited in the s9.13.1 close note | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--9][2] | Verify the idle-agenda documentation issue was reconciled and the latest gate evidence is represented | 2 |
| read-by | [agent:gp--code][3] | Verify the new docs URL follow-up title, scope, and required CI evidence | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s8.3.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.gp.md

<!-- sase:referenced-by:end -->
