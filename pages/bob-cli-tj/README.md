# Bead: bob-cli-tj — Retire the legacy \[\[area\]\] top-level compatibility after its release train

[Bead Pages](../README.md) / bob-cli-tj

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t6.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t6.8.1.land.md) · **Size:** medium
**Created:** 2026-12-03 06:14:47 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-tm][1] | Same release-train gate: tj retires the legacy [[area]] top-level allowance, tm the [[org]] all_time allowance; both wait on a published release and can ship together. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tm/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-t6.8.1.3 note #4; triaged by bob-cli-t6.8.1.land. The approved plan plan:202612/areas_reroot.md and decisions:areas-hang-from-the-vault-root deliberately keep the legacy train. Before removal, verify a published bob-cli release contains ad296c2ba and every host passes currency checks. Vault commit 1925645c3 has no remaining [[area]] parents. Known implementation sites: exact area.md edge and area_parent_legacy_root in src/native/areas/graph.rs and props/contract/issues.rs; legacy area parent in pomodoro_themes/scan.rs; bob-plugins 279-plugin-pomodoro-themes.js, 241af-plugin-areas-data.js, and tree-walk area.md sentinel only if no remaining use needs it. Keep type: [[area]], project.md sentinel, root.md identity, hues, and catalogs intact. Use /sase_repo for linked repositories and follow their tests/deploy rules. Update compatibility fixtures and docs, verify just check and focused plugin suites. The root cause and removal sites are known and bounded across two repos, hence medium.

---

\## Feature proposal

Remove the explicitly temporary legacy [[area]] top-level edge and teaching warning after the release and host-currency prerequisites hold.

The approved re-root design intentionally retains this compatibility for one published train; removing it during landing would violate the rollout contract.

## Notes

[2026-12-06T17:49:04Z · bob-cli-us.3--1] RELEASE GATE MET (bob-cli-us.3, 2026-12-06): bob-cli v0.7.0 (bob-obsidian 0.6.0 -> 0.7.0) shipped 2026-12-06T17:24:45Z, https://github.com/bobs-org/bob-cli/releases/tag/v0.7.0, tag commit ce758da75 on CI-tested 73676be1d. Verified `git merge-base --is-ancestor ad296c2ba v0.7.0` succeeds (and ad296c2ba is NOT in v0.6.0), so the published-release prerequisite holds. The other prerequisite, every host passing currency checks on 0.7.0, was not checked here and remains for whoever picks this up.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tj: Retire the legacy [[area]] top-level compatibility after its release train [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t6.land][1] | Check whether the legacy-train retirement task also covers the [[org]] periods acceptance from t6.7 #1 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.land/README.md

<!-- sase:referenced-by:end -->
