# Bead: bob-cli-l0 — vault-sync clobber detection treats a shared minute-resolution created: value alone as foreign-note identity

[Bead Pages](../README.md) / bob-cli-l0

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-k3.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-k3.land.md) · **Size:** medium
**Created:** 2026-11-12 13:52:13 EST · **Closed:** 2026-11-17 22:16:21 EST

## Description

\## Bug

- **Location:** `src/native/vault_clobber.rs IdentityMatch::is_identity / identity_match`

`src/native/vault_clobber.rs` treats a matching `created:` value as identity evidence on its own (`IdentityMatch::is_identity`: `self.created || self.prj || self.shared_new_ids >= 3`). `created` has minute resolution, so two unrelated notes that share one creation minute look like the same note.

Proposed by bob-cli-k3.9, note #1 (the vault-cutover phase of epic bob-cli-k3). The approved cutover merged the `restaurant.md` type stub, created 2026-06-11 13:07, into `eat.md`, carrying that `created` value along. `project.md` has the same timestamp, so `bob vault-sync` classified the valid `eat.md` edit as a clobber of a foreign note and quarantined it. The agent restored it with the equivalent canonical ISO timestamp and kept the quarantine copy and log.

Repro sketch: in a scratch git vault, commit two notes whose `created:` values match to the minute. Then rewrite one so its body is displaced and it takes the other's `created:` value (or copy one note's frontmatter into the other), and run vault-sync's clobber scan. It reports a clobber with `created` as the only evidence.

Fix direction: a shared `created` value should count as identity only alongside corroborating evidence (shared new block IDs, a `^prj` line, title or alias overlap), or only when it has sub-minute precision.


Valid edits that legitimately carry or share a created minute are quarantined and need manual restoration; this showed up during the album cutover.

## Notes

[2026-11-18T03:16:21Z · bob-cli-my.land] Verified fix 2f14eef5 and all clobber regression results in current named check e1d8a4363162f5aa75feefe4432a1420: created-only identity rejects at minute and second precision; created plus one newly shared task ID, standalone matching prj, and shared-ID strong evidence remain supported. The scratch-vault shared-created-minute test passes with both valid notes untouched and no quarantine; existing incident/clobber recovery tests retain protection. The phase my.4 had closed itself without this task close; this landing completes that omitted bookkeeping. No live-vault changes.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-l0: vault-sync clobber detection treats a shared minute-resolution created: value alone as foreign-note identity [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-mr.land--2][1] | Need T2 candidate status | 2 |
| read-by | [agent:bob-cli-my.4][2] | Check all recorded task notes for phase-specific remaining work | 2 |
| read-by | [agent:bob-cli-my.land][3] | Verify original defect and every task note against phase completion | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-mr.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-my.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-my.land.md

<!-- sase:referenced-by:end -->
