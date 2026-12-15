# Bead: bob-cli-p6 — Adopt walk\_by: status on the subscriptions and eat albums once apollo runs a bob with record\_walk\_groups\_v1

[Bead Pages](../README.md) / bob-cli-p6

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-oj.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-oj.land.md) · **Size:** small
**Created:** 2026-11-21 20:52:55 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-oj][1] | Epic that added walk_by and deferred this adoption at its apollo host gate |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-oj/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-oj.7 (note #1, PROPOSED FOLLOW-UP) and triaged by the bob-cli-oj land agent.

\## Context

The bob-cli-oj plan's adopt-and-prove host gate says to adopt nothing until every host (athena, apollo, mac) runs vault plugins matching origin/master and a bob whose `bob albums list -f json` reports the `record_walk_groups_v1` capability. athena and the Mac passed (evidence file:explicit:1d4596dfd90d9c6ce4174d6a). apollo has failed every attempt so far:
- bob-cli-oj.7: tailscale ping and SSH via `apollo` and `apollo-do` timed out all session.
- bob-cli-oj.land, 2026-11-21 ~20:50 EST: `tailscale ping apollo` answers, but SSH through both `apollo` and `apollo-do` stalls ("Connection timed out during banner exchange").

walk_by first landed in bob-cli e11f2a0c, after the v0.5.0 tag, so apollo's bob version is still unknown. `sase_blog_zettel` already has `walk_by: section`; Bryan set it from the Mac (vault 52c909faa). The plan's `walk_more_albums=no` keeps movies and podcasts untouched.

\## Steps

1. When apollo answers SSH, confirm `bob albums list -f json` there reports `record_walk_groups_v1`, and that its vault `bob-navigation-hotkeys` and `bob-ledger-tools` manifests match origin/master.
2. On a host that passes, run `bob albums update` to set `walk_by: status` on `subscriptions` and `eat`.
3. Run `bob albums sync` per album: dry-run, review that only walk lines change, then apply.
4. Confirm `[n` / `]n` finish a status group before entering the next, and that `[N` / `]N` land on group heads.

---

\## Feature proposal

Set walk_by: status on subscriptions and eat with bob albums update, then run bob albums sync, once every host (apollo is the holdout) runs a bob reporting record_walk_groups_v1.

bob-cli-oj met its acceptance by recording the blocking host (apollo unreachable over SSH). The adoption cannot run until apollo is verifiable, which is outside the epic's control, and the epic is closing.

## References

- file:explicit:1d4596dfd90d9c6ce4174d6a

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-p6: Adopt walk_by: status on the subscriptions and eat albums once apollo runs a bob with record_walk_groups_v1 [ready]"]
```
