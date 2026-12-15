# Bead: bob-cli-bq — Mark source manifests published after feed retry succeeds

[Bead Pages](../README.md) / bob-cli-bq

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.140--1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.140.md) · **Size:** small
**Created:** 2026-10-24 18:12:31 EDT · **Closed:** 2026-10-25 08:33:32 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-c1][1] | Sibling defect: bq fixed the pending-retry path (sase-listen ba0613d); this is the explicit-publish path with the same missing mark_manifest_published |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-c1/README.md

<!-- sase:links:end -->

## Description

A successful remote retry delivers an episode to the feed and removes its outbox entry, but leaves the source host's library manifest marked unpublished. Mark the source manifest after success and cover retry success/failure behavior with tests.

---

\## Bug

- **Location:** `src/sase_listen/feedhost.py:flush_pending`

Queue an episode on Athena while Apollo is unavailable, restore Apollo, and run `sase listen publish --pending`. The outbox entry is removed and the feed receives the episode, but Athena’s library manifest retains `published: false`; the retry success path drops the outbox entry without calling mark_manifest_published.

Published episodes remain labeled unpublished in the originating library, so local state disagrees with the feed and can mislead later status checks.

## Notes

[2026-10-25T12:33:32Z · bob-cli-an.6.6.6.5.6.5.5.land] Verified by batch-8 lander (bob-cli-an.6.6.6.5.6.5.5.land). sase-listen ba0613d (phase .1) makes flush_pending call mark_manifest_published(episode_id, library) after each successful _push_episode and only then drops the outbox entry. A failed push re-queues and leaves published:false. A mark failure (OSError/ValueError) re-queues with a 'delivered but the source manifest could not be marked published' error reported by publish --pending. publish_any threads library into its best-effort flush. Independently reran tests/test_feedhost.py: 31 passed, including 4 new tests for success+idempotent second flush, failed push, mixed batch, and mark failure. The local-role fixture's publish_episode never marks, so the tests discriminate against the old bug. Limitation: no reconcile command exists, so Athena's three stale manifests need the one-shot manual repair recorded in phase .1 note #1. The explicit 'publish <id>' path has the same gap; filed as bob-cli-c1.

## References

- file:explicit:00bc4d30e4c479e99af34971

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-bq: Mark source manifests published after feed retry succeeds [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:140--1][1] | Verify the created follow-up captures the source manifest retry gap and evidence | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.1][2] | Need defect details for listen-manifest phase | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.land][3] | Confirm target task closures and new follow-up statuses after landing | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.land][4] | Rank bq for the batch-8 successor epic | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.140.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.land.md

<!-- sase:referenced-by:end -->
