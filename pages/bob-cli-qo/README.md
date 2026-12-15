# Bead: bob-cli-qo — Isolated drawer annotation test fails on the Stale drawer expectation

[Bead Pages](../README.md) / bob-cli-qo

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.g4--code` · **Size:** large
**Created:** 2026-11-26 13:39:20 EST · **Closed:** 2026-11-27 10:08:03 EST

## Description

Observed at base SHA 478d5233100d45ba27d1bf29530eb790a36a8837 during just check: native::capture::block_diff::tests::annotate_drawer_lines_uses_after_snapshot_except_removed fails at src/native/capture/block_diff.rs:708 because the actual after-snapshot annotations omit the Stale drawer while the expected list includes it. An immediate isolated cargo test --lib rerun reproduced the identical left/right values. The implementation did not modify src/native/capture/block_diff.rs.

---

\## CI failure

- **Node:** `native::capture::block_diff::tests::annotate_drawer_lines_uses_after_snapshot_except_removed`

The test failed in the full workspace check and again immediately when run by itself on the same tree with the same missing Stale drawer annotation.

## Notes

[2026-11-27T13:07:55Z · bob-cli-qj.land] No longer reproduces (bob-cli-qj land agent): on bob-cli master eef6cc07, cargo test --lib (RUST_TEST_THREADS=16) passes 8245/0 with 5 ignored, including native::capture::block_diff::tests::annotate_drawer_lines_uses_after_snapshot_except_removed, and cargo test --test cli passes 4279/0. The 34 lib + 39 cli drawer/capture baseline failures that bob-cli-qj.1 and bob-cli-qj.2 proposed as follow-ups are gone too. Likely fixed by 8025ab3c (bob-cli-ph bold true-case golden migration). Candidate for closing as resolved.

[2026-11-27T15:08:03Z · 1h4] Triage 2026-11-27: 8025ab3c migrated the block_diff.rs golden from STALE to **Stale**; bob-cli-qj.land note #1 records lib 8245/0 including this node on eef6cc07.

## References

- file:explicit:1ab145e7f3b1233e189893e2

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-qo: Isolated drawer annotation test fails on the Stale drawer expectation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-qj.2][1] | Check whether this existing task tracks the confirmed clean-base drawer test failure | 1 |
| read-by | [agent:g4--code][2] | Review the drafted isolated drawer annotation CI failure before marking it ready. | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-qj.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.g4.md

<!-- sase:referenced-by:end -->
