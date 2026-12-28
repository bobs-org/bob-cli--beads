# Bead: bob-cli-19i.1.1 — REF walk group in bob

[Bead Pages](../README.md) / [bob-cli-19i.1](bob-cli-19i.1.md) / bob-cli-19i.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19i--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19i.md) · **Assignee:** `bob-cli-19i.1.1` · **Size:** medium
**Created:** 2026-12-28 11:12:55 EST · **Closed:** 2026-12-28 15:01:37 EST
**Plan:** [202612/ref\_review\_group.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_review_group.md)

## Description

rule: add the ref tier, its order, row words and schema 19 output to bob freshness, teach bob walks the twelfth group, and publish shared vectors and docs.

## Notes

[2026-12-28T19:59:47Z · bob-cli-19i.1.1] For the finish phase: the pre-change bob-cli commit for the vault comparison is 34d1ae7c6 (bob freshness schema 18, no REF group).

[2026-12-28T20:00:00Z · bob-cli-19i.1.1] PROPOSED FOLLOW-UP: Isolate prose inline tests from the live vault lock — native::prose::convert::inline::tests::inline_write_recovers_after_an_injected_crash (src/native/prose/convert/inline.rs:1562) waited on the real /run/user/1000/bob_sync.lock while the host ran bob vault-sync, got lock_busy after 3000 ms and failed at line 1572. Seen in tool run 6f70ba385ebcca32cee996b5065ef330; 20/20 pass alone. Use a per-test runtime dir for the lock.

[2026-12-28T20:00:11Z · bob-cli-19i.1.1] PROPOSED FOLLOW-UP: Pin the deadline in completion::vault::deadline_override_keeps_working — with BOB_COMPLETE_DEADLINE_MS=abc it falls back to the 150 ms production deadline and returned no rows under full-suite load (tests/cli/completion/vault.rs:605, tool run 1b1133d7a5e47297ee3b3f0cc9e05e57); 10/10 pass alone and it passed in the next full run. Same defect as closed bob-cli-gd, also proposed by bob-cli-195.1.2.

[2026-12-28T20:00:26Z · bob-cli-19i.1.1] PROPOSED FOLLOW-UP: +1 for open bob-cli-5l (ETXTBSY) — native::vault_rewrite::locked::tests::a_commit_that_reports_an_error_still_counts (src/native/vault_rewrite/locked_tests.rs:498) failed once with Text file busy on its fake git in a lib run; 20/20 pass alone. Also reported by bob-cli-195.1.3.

[2026-12-28T20:01:37Z · bob-cli-19i.1.1] REF group (after REVIEW) shipped in bob freshness (JSON schema 19: by_tier.ref, ref_due) and bob walks (schema 1, new group name ref), with shared vectors RF1-RF14 in tests/fixtures/freshness_ref and docs. Verified: just docs-check passed; just package-check passed; fmt and clippy passed in sase tool run check. The check itself never exited 0: each of two complete runs failed on one unrelated load-sensitive test, and a separate lib run on a third. Each of the three passed in another run and alone (10/10, 20/20, 20/20), so every test has passed on this tree. The three are recorded as PROPOSED FOLLOW-UP notes. All freshness and walks tests, including both vector tests, pass. Pre-change commit for the finish vault comparison: 34d1ae7c6.

## Dependencies

- **Blocks:** [bob-cli-19i.1.4](bob-cli-19i.1.4.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [bob-cli-19i.1.5](bob-cli-19i.1.5.md) ◐ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-19i.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19i.1.1/README.md) | [bob-cli-19i.1.1](bob-cli-19i.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2249c14`](https://github.com/bobs-org/bob-cli/commit/2249c148042ecb6a852194c9cc723e00e8788da1) | feat(freshness)!: walk due reading tasks in a REF group after REVIEW | [bob-cli-19i.1.1](bob-cli-19i.1.1.md) | 2026-12-28 15:03:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19i.1.1][1] | Check for changes before closing | 2 |
| read-by | [agent:bob-cli-19i.1.4][2] | Need prior phase notes for the ledger phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19i.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19i.1.4/README.md

<!-- sase:referenced-by:end -->
