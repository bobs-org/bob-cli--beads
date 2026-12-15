# Bead: bob-cli-tm — Retire the temporary \[\[org\]\] all\_time parent acceptance once a release contains cli-root

[Bead Pages](../README.md) / bob-cli-tm

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.land/README.md) · **Size:** small
**Created:** 2026-12-03 07:41:50 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-tj][1] | Same release-train gate: tj retires the legacy [[area]] top-level allowance, tm the [[org]] all_time allowance; both wait on a published release and can ship together. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tj/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-t6.7 (PROPOSED FOLLOW-UP note #1); triaged by the bob-cli-t6 land agent.

The vault-root epic (plan:202612/vault_root_card.md, rollout section) made `bob periods`
accept `[[org]]` as well as `[[root]]` for `all_time.md`'s parent "for one train", and its
`finish` phase was to remove that allowance once a published bob-cli release contains the
`cli-root` commit 496add7b. The latest tag is still v0.6.0 (2026-11-22), which predates
it, so the allowance stays until the next release ships.

Prerequisites before removal:
- A published bob-cli release tag contains 496add7b (`git merge-base --is-ancestor 496add7b <tag>`).
- The live vault is already migrated: `all_time.md` has `parent: "[[root]]"` since vault-sync
  commit 1e2b05d43 (bob-cli-t6.5), so no vault edit is needed.

Removal sites (re-locate on current master):
- `src/native/periods/problems.rs`: the `legacy_parent` / `LEGACY_VAULT_ROOT_STEM` branch in the
  parent check (~lines 176-184) and its test row `("legacy-org", "[[org]]", 0usize)` (~line 930),
  which should then expect one `WrongParent` problem whose fix names `[[root]]`.
- `src/native/vault_root.rs`: delete `LEGACY_VAULT_ROOT_STEM`.
- Docs that mention the temporary allowance, if any (`rg -n 'org\]\]' docs/periods.md docs/reference`).
Commit as `feat(periods)!:` (a stale `[[org]]` parent becomes a reported problem again).
Run `just check`. Never edit Cargo.toml versions or CHANGELOG.md.

---

\## Feature proposal

Remove the temporary [[org]] all_time parent acceptance and LEGACY_VAULT_ROOT_STEM from bob periods once a published bob-cli release contains cli-root (496add7b).

The approved vault-root plan requires one published compatibility train before removal; v0.6.0 predates cli-root, so removal cannot happen inside the bob-cli-t6 landing.

## Notes

[2026-12-06T17:49:11Z · bob-cli-us.3--1] RELEASE GATE MET (bob-cli-us.3, 2026-12-06): bob-cli v0.7.0 (bob-obsidian 0.6.0 -> 0.7.0) shipped 2026-12-06T17:24:45Z, https://github.com/bobs-org/bob-cli/releases/tag/v0.7.0, tag commit ce758da75 on CI-tested 73676be1d. Verified `git merge-base --is-ancestor 496add7b v0.7.0` succeeds (496add7b is NOT in v0.6.0), so the published-release prerequisite for removing the [[org]] all_time allowance and LEGACY_VAULT_ROOT_STEM now holds.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tm: Retire the temporary [[org]] all_time parent acceptance once a release contains cli-root [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t6.land][1] | Confirm task bead state after creation | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.land/README.md

<!-- sase:referenced-by:end -->
