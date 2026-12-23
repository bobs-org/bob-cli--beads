# Bead: bob-cli-13q.1.10 — Queue dispatch writes without exposing a claimed request again

[Bead Pages](../README.md) / [bob-cli-13q.1](bob-cli-13q.1.md) / bob-cli-13q.1.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13q--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.md) · **Assignee:** `bob-cli-13q.1.10` · **Size:** medium
**Created:** 2026-12-22 18:33:41 EST · **Closed:** 2026-12-23 07:49:35 EST
**Plan:** [202612/conflict\_recovery.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/conflict_recovery.md)

## Description

dispatch: Queue anchors, claims and refusal changes, project pending work into agent reads, and prove the dispatch contract through sleep, retry and supersession.

## Notes

[2026-12-23T12:49:08Z · bob-cli-13q.1.10] HOOK for refs (1.11): a writer queues with note_queue::enqueue::route (Direct, Queue or Wait), then enqueue::enqueue(queue, host, ts, Draft) and enqueue::file_change(vault, host, &[Queued]). Give that file change and the other new files to vault_rewrite::write_locked in one call, queue last, while holding bob_sync.lock (AgentsVault::carry_out in agents/queued.rs is the example). A new change type needs an Operation variant, its entry in operation::supported, and a plan; Plan::Make.files takes several files for one commit. note_queue::projection::Projection is the notes with everything queued in them; never write a projected note back whole. docs/vault-git-sync.md still says that reference intake writes directly.

[2026-12-23T12:49:17Z · bob-cli-13q.1.10] HOOK for prove (1.12): the enrolled Mac needs the same agents.writer and agents.machines as the servers. Without them queued dispatch changes stay queued (Plan::Blocked) and show as the last error in bob vault-sync status. Servers queue a type only after an enrolled machine has published it, so update and sync the Mac first. New JSON is additive: queued: true on requests, anchor, bind and refuse, and the error note_queue_pending (exit 1), which the sase-bob bridge at the checkout I read does not turn into a refusal. BOB_VAULT_REWRITE_TEST_DIE_AFTER=N (debug builds) stops a write after N files for crash drills.

[2026-12-23T12:49:23Z · bob-cli-13q.1.10] PROPOSED FOLLOW-UP: flaky test capture_clip::pins concurrent_saves_all_land_whole — failed once in a full library run on a loaded athena (load above 40) with "saved clips are busy: Resource temporarily unavailable"; passed 15 of 15 alone and in the two later full runs. Twelve threads save twice each and wait for one lock under the normal timeout, so a slow machine can run out of it. This phase does not touch that code.

[2026-12-23T12:49:29Z · bob-cli-13q.1.10] PROPOSED FOLLOW-UP: just docs-check fails its lint gate without this change — keyboard.md (6001 words) and protocol.md (6002) from bob-mac-capture are over the 6000-word limit. bob-cli-13m.1 already has a note about both, so check there before filing anything. All later docs gates pass when run past that lint error.

[2026-12-23T12:49:35Z · bob-cli-13q.1.10] Servers queue anchor, claim (with --supersedes) and refuse for the enrolled machine; every machine reads requests, anchor, bind and refuse with queued changes already in the notes. An agent note, dispatch_host, a prior note's next and the queued change are one crash-recoverable write without a commit. Verified on master 2152ba174 plus this change: fmt and the clippy gate clean; 11068 library, 5696 CLI and 989 other tests pass; package-check passes before the last fast-forward; every docs gate passes except lint, which only reports two bob-mac-capture pages (see note). 18 new fleet tests cover a sleeping Mac, restarts, twins, machine-only edits, adoption, supersession, rerouting, dismissal, moves, crashes and retries. The sase-bob bridge client ran its real command sequence against this build in a scratch vault: requests, targeted and attachment reads, anchor, claim, replays, update, refuse, clear, sync and conflict.

## Dependencies

- **Blocks:** [bob-cli-13q.1.11](bob-cli-13q.1.11.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13q.1.9](bob-cli-13q.1.9.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13q.1.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.10/README.md) | [bob-cli-13q.1.10](bob-cli-13q.1.10.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`a9c3651`](https://github.com/bobs-org/bob-cli/commit/a9c365192ed6d62855a2cda156477230f1ac51ba) | feat(agents): queue dispatch writes on servers for the enrolled machine | [bob-cli-13q.1.10](bob-cli-13q.1.10.md) | 2026-12-23 07:50:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13q.1.10][1] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-13q.1.11][2] | Prior phase notes define the queue interface this phase builds on | 1 |
| read-by | [agent:bob-cli-13q.1.12][3] | Need the notes earlier phases left for the drill | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.10/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.11/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.1.12.md

<!-- sase:referenced-by:end -->
