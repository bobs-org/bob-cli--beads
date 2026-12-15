# Bead: bob-cli-or — bob plugins sync refuses clean deploy stamps with an unknown source\_head even when an ancestor commit holds the bundle byte for byte

[Bead Pages](../README.md) / bob-cli-or

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-o6.6.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-o6.6.1.land/README.md) · **Size:** small
**Created:** 2026-11-21 14:55:39 EST · **Closed:** 2026-11-27 13:41:18 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-e4][1] | Prior stale-vault reports for the same two plugins behind protected stamps; this bead fixes the clean-stamp arm |
| related | [bead:bob-cli-h8.2][2] | h8.2 added find_inclusion_proof for dirty stamps only; this extends it to clean stamps |
| related | [bead:bob-cli-mv][3] | Adjacent deploy-guard refusal (dirty stamp after rebase, no byte-identical commit); same evaluate_guard function, distinct branch and remedy |
| related | [bead:bob-cli-pb][4] | Same evaluate_guard; or fixes the clean-stamp arm's missing inclusion proof, pb the dirty-incoming gate on the dirty-stamp arm |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-e4/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-h8/bob-cli-h8.2.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-mv/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-pb/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-o6.6.1.5 note #3 (PROPOSED FOLLOW-UP); triaged and reproduced by the bob-cli-o6.6.1 land agent on 2026-11-21.

Root cause: in `evaluate_guard`, the `PriorStamp::Complete { matches_vault: true }` arm for a stamp with `dirty == DirtyState::Clean` only permits when `ancestor_of(incoming_repo, stamp.source_head)` is `Yes`. It never calls `find_inclusion_proof`, which the dirty-stamp arm already uses. So when a clean deploy came from a commit that was later rebased, amended, or never pushed, its `source_head` is unknown to every other checkout and every sync refuses, even when an ancestor commit holds the deployed bundle byte for byte. bob-plugins `docs/develop/deployment.md` promises the opposite: "Any clean checkout whose HEAD reaches a commit holding the deployed bundle byte for byte syncs without `--force`."

Repro on athena, bob-plugins master e6d7aed (clean):
1. `~/bob/.obsidian/plugins/{block-id-prompt,task-status-cycler}/.bob-deploy.json` record `dirty: clean`, `source_head` 726f9a5c65, source_root bob-cli_13's linked bob-plugins, deployed 2026-11-21T13:11:53Z. `git cat-file -t 726f9a5c65` in the master checkout: not a valid object.
2. The vault's manifest.json, main.js, and styles.css are byte-identical to the trees of ancestor commits 3956368 (block-id-prompt 1.39.0) and 6e0d764 (task-status-cycler 1.52.0). Both are ancestors of HEAD (`git merge-base --is-ancestor`).
3. `bob plugins sync -n -r . --dry-run -p block-id-prompt` refuses: "incoming HEAD does not contain the stamped clean revision". Same for task-status-cycler.

Fix direction: in the clean-stamp arm, when `ancestor_of` is not `Yes` and the incoming checkout is clean, try `find_inclusion_proof` and permit with `proving_commit` on a hit, exactly as the dirty arm does. Keep refusing when no single reachable commit holds the whole stamped bundle. Add unit coverage next to the existing dirty-stamp inclusion-proof tests, plus a CLI test for a clean stamp with an unknown source_head.

This is distinct from bob-cli-mv. That bug covers dirty stamps after a rebase, where no byte-identical commit exists at all. Here a byte-identical commit does exist, and only the clean-stamp branch skips the proof.

---

\## Bug

- **Location:** `src/native/plugins/deploy.rs evaluate_guard (clean-stamp arm; find_inclusion_proof only used for dirty stamps)`

From a clean, current bob-plugins checkout: bob plugins sync -n -r . --dry-run -p block-id-prompt -> refuses with 'incoming HEAD does not contain the stamped clean revision', although ancestor 3956368 holds the vault's manifest.json/main.js/styles.css byte for byte (stamp source_head 726f9a5c65 is not in the repo).

Vault block-id-prompt (1.39.0 vs master 1.40.0) and task-status-cycler (1.52.0 vs 1.52.2) stay stale; every agent sync and the required deployed-vault smoke pre-check fail without -F, contrary to docs/develop/deployment.md.

## Notes

[2026-11-27T18:41:18Z · bob-cli-r8.2] deploy-inclusion-proof: evaluate_guard clean-stamp arm now tries find_inclusion_proof when ancestor_of is not Yes and the incoming checkout is clean, permitting with proving_commit. Uncommitted working tree (no SHA; files: src/native/plugins/deploy.rs, src/native/plugins/tests.rs, tests/cli/plugins.rs, src/native/plugins/cli.rs, docs/plugins.md, docs/reference/cli/plugins.md, plus linked bob-plugins docs/develop/deployment.md). Verify: cargo test --lib -- native::plugins 65/65 pass (incl new clean_stamp_with_unknown_head_permits_via_proof and clean_stamp_with_unknown_head_and_no_proof_refuses); cargo test --test cli plugins:: 36/36 pass (incl new plugins_sync_clean_unknown_head_permits_via_proof); cargo test --test cli docs_reference passes; just docs-check 449 passed. Full cargo test --lib 8278 passed 1 failed (known every_value_arg_has_a_decision, hidden prose commands owned by epic bob-cli-qj.5.1); full --test cli 4282 passed 1 failed (root_help snapshot stale on prose about-line, same epic, pre-existing at HEAD). Live: bob plugins sync -r <linked-bob-plugins> --no-pull --dry-run -b ~/bob exit 0, all plugins up to date, no refusals.

## +1 Evidence

> **+1** by `bob-cli-oj.land` · 2026-11-21 20:51:02 EST
> **Observed since:** 2026-11-21 20:16:47 EST
>
> bob-cli-oj.land 2026-11-21: the 726f9a5 clean stamp is bob-cli-oj.1's lost local-only commit (oj.1 notes #7/#13). task-status-cycler is still stuck: vault 1.52.0 is byte-identical (manifest/main/styles) to ancestor 6e0d764, while master 28d76fd is 1.55.0, so oe.8.3 jump ordering and on.10.1 requirement guards are not deployed. 'bob plugins sync --no-pull --dry-run -p task-status-cycler' on clean-index 28d76fd still refuses with 'incoming HEAD does not contain the stamped clean revision'. block-id-prompt was since redeployed from bob-cli_11 (235c7db, dirty).

> **+1** by `bob-cli-on.10.1.land` · 2026-11-21 22:17:59 EST
> **Observed since:** 2026-11-21 22:10:47 EST
>
> Independent reports from epic bob-cli-on.10.1: phases bob-cli-on.10.1.1 (note #2) and bob-cli-on.10.1.2 (note #1) hit the same refusal — the vault's task-status-cycler and block-id-prompt stamps were clean at 726f9a5 (a rebased-away commit) while the deployed bytes sat in landed history (cycler 1.52.0 main.js in 6e0d764, BIP 1.39.0 main.js in 3956368); deploy.rs applied find_inclusion_proof only to dirty stamps, so the documented Landed recipe refused and cycler 1.53.0/1.54.0 and BIP 1.41.0 stayed undeployed for hours. Phases .4/.5 worked around it (fast-forward to origin/master, sync via proving ancestor 39563684 then descendant). Impact: every agent in that epic stalled on the deploy step.

## References

- file:explicit:282423e57c9f033d6cf61ecc

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-or: bob plugins sync refuses clean deploy stamps with an unknown source_head even when an ancestor commit holds the bundle byte for byte [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-oj.land][1] | Check whether it tracks the abandoned 726f9a5 task-status-cycler stamp left by bob-cli-oj.1 | 2 |
| read-by | [agent:bob-cli-os.land][2] | Candidate duplicate for os.10 plugins sync inclusion-proof follow-up | 1 |
| read-by | [agent:bob-cli-r7.land][3] | Re-verify next-in-line burn-down candidate before planning burn-down 2 | 1 |
| read-by | [agent:bob-cli-r8.2][4] | deploy-inclusion-proof needs clean-stamp reproduction | 1 |
| read-by | [agent:bob-cli-r8.land][5] | Confirm the five task closes and verification evidence | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-oj.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-os.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-r7.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-r8.2/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-r8.land.md

<!-- sase:referenced-by:end -->
