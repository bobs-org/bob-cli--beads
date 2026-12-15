# Bead: bob-cli-n0 — Album schema-writer e2e self-test: held-lock apply makes 2 commits instead of 1

[Bead Pages](../README.md) / bob-cli-n0

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ms.land` · **Size:** large
**Created:** 2026-11-17 22:16:09 EST · **Closed:** 2026-11-27 10:07:45 EST

## Description

`scripts/obsidian-album-schema-writer-e2e.cjs --self-test` fails its held-lock scenario:
`Error: held-lock apply must create exactly one commit, saw 2` (selfTest, script line ~643).

The scenario holds the vault lock with a holder process, previews a `choice.add` on the
`eat` album through `createAlbumUpdateSession`, applies through real
`bob albums update eat -f json -i -`, and expects exactly one new commit after the wait.
Two commits appear.

Evidence:
- bob-cli-ms.4 note #3: reproduced on clean bob-plugins 137c77f with that phase stashed.
- bob-cli-ms.5 note #2: still failing with BOB_BIN=/home/bryan/.cargo/bin/bob (bob 0.5.0).
- bob-cli-ms.land (2026-11-18): reproduced again on bob-plugins origin/master f8a8619 with
  BOB_BIN=/home/bryan/.cargo/bin/bob (bob 0.5.0, built from bob-cli master with the
  records envelope). Command: `BOB_BIN=$HOME/.cargo/bin/bob node
  scripts/obsidian-album-schema-writer-e2e.cjs --self-test` → exit 1.

The Record Card epic (bob-cli-ms) never touches `bob albums update` or the album session;
its own record-writer self-test passes. Root cause unknown: find out where the second
commit comes from (the holder process, a pre/post vault-sync commit, or a bob-cli
change in lock/commit behavior since the self-test was written), then fix the writer or
the test's expectation, whichever is wrong.

---

\## CI failure

- **Node:** `scripts/obsidian-album-schema-writer-e2e.cjs --self-test (held-lock apply)`

Fails identically on three separate runs across trees (137c77f, the ms.5 tree, f8a8619) with the same count of 2; deterministic real-bob scratch vault.

## Notes

[2026-11-27T15:07:45Z · 1h4] Triage 2026-11-27: bob-plugins 2e17910b settles the Undo race through vault-sync before the held-lock stanza; BOB_BIN=~/.cargo/bin/bob node scripts/obsidian-album-schema-writer-e2e.cjs --self-test prints 'self-test complete (bob 0.6.0)'.

## +1 Evidence

> **+1** by `bob-cli-nh.7.1.land` · 2026-11-20 08:05:00 EST
> **Observed since:** 2026-11-20 07:59:59 EST
>
> Proposed by bob-cli-nh.7.1.3 note #2: album schema-writer held-lock self-test creates two commits instead of one, identically on the clean phase base. This independently corroborates the exact existing n0 node; intention-card commits do not modify that runner. Lander relays attributed phase evidence, not a new self-test run.

> **+1** by `bob-cli-o6.4.1.land` · 2026-11-20 21:16:02 EST
> **Observed since:** 2026-11-20 21:09:59 EST
>
> Proposed by bob-cli-o6.4.1.1 note #2: schema-writer --self-test with bob 0.5.0 fails held-lock apply: expected one commit, saw two, identically on clean origin/master. Same held-lock album writer scenario tracked here; collection-title work never edits that writer. Attributed phase observation, not a fresh lander execution.

> **+1** by `bob-cli-pf.6.1.land` · 2026-11-24 09:09:40 EST
> **Observed since:** 2026-11-24 09:03:47 EST
>
> Relayed by bob-cli-pf.6.1 land from child PROPOSED FOLLOW-UP notes (pf.6.1.4 #3/#9): obsidian-album-schema-writer held-lock self-test again saw two commits instead of one in the aggregate bob-plugins npm test, reproduced identically on clean bob-plugins e9d202c0 (clean-base-generic.log) and clean da688dd3; retained in artifact file:explicit:85b3b710894edb85fafa6063 logs. Not caused by the frontmatter takeover epic.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-n0: Album schema-writer e2e self-test: held-lock apply makes 2 commits instead of 1 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-n7.land--a][1] | Check current status, epic ownership, and triage notes from 2026-11-17 onward | 4 |
| read-by | [agent:bob-cli-pf.6.1.4--1][2] | Compare held-lock self-test failure with tracked clean-base regression | 1 |
| read-by | [agent:bob-cli-pf.6.1.4--2][2] | Review assigned acceptance criteria and tracked generic test failures | 1 |
| read-by | [agent:bob-cli-pf.6.1.land][3] | Candidate duplicate for follow-up triage | 2 |
| read-by | [agent:bob-cli-pl.6.1.5--2][4] | Identify existing tracker for identical clean-base held-lock writer failure | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n7.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-pf.6.1.4.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pf.6.1.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-pl.6.1.5.md

<!-- sase:referenced-by:end -->
