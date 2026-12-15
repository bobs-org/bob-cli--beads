# Bead: bob-cli-c1 — sase-listen explicit publish never marks the source library manifest published

[Bead Pages](../README.md) / bob-cli-c1

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.land.md) · **Size:** small
**Created:** 2026-10-25 08:32:26 EDT · **Closed:** 2026-10-25 09:29:36 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-bq][1] | Sibling defect: bq fixed the pending-retry path (sase-listen ba0613d); this is the explicit-publish path with the same missing mark_manifest_published |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-bq/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `sase-listen src/sase_listen/feedhost.py:publish_any and src/sase_listen/cli/publish_cmd.py:run_publish`

Proposing bead: bob-cli-an.6.6.6.5.6.5.5.land (lander of epic bob-cli-an.6.6.6.5.6.5.5), found while verifying phase bob-cli-an.6.6.6.5.6.5.5.1 (bob-cli-bq). Not caused by that epic. Phase .1 fixed only the pending-retry path (sase-listen ba0613d, `flush_pending` now calls `mark_manifest_published`). The explicit publish path was never in bq's scope and still has the same gap.

Reading sase-listen master ba0613d: `mark_manifest_published` is called from exactly three places. They are `receive_episode` on the feed host (feedhost.py:491, which marks only the host's copy), `flush_pending` (feedhost.py:663, the new bq fix), and render auto-publish (pipeline.py:2462). `run_publish` in cli/publish_cmd.py runs `publish_any(...)` for an explicit `sase listen publish <id>` / `--latest`, and nothing in it marks the source manifest:
- remote role: `publish_any` packs the episode and runs `feed receive` on the host; the originating library manifest is never marked.
- local role: `publish_any` -> `_push_episode` -> `feed.publish_episode`, which copies into the feed dir but never marks the library manifest.

Repro (isolated fixture, mirrors tests/test_feedhost.py's `_feed_config` + `_write_library_episode`): write a library episode with `published: false`, call `publish_any(episode_id, cfg, library=lib_dir)` with a local feed config (or run `sase-listen publish <id>` against that config). The feed gains the episode, but `read_manifest(episode_id, lib_dir)["published"]` stays False. The remote role behaves the same: only the host-side copy is marked.

Fix sketch: after a successful explicit publish in either role, call `mark_manifest_published(episode_id, library)` with the same OSError/ValueError handling bq used, and add success and failure tests. The CLI has no `--library` flag, so `library=None` resolves to `library_dir()`.


The originating library keeps `published: false` for episodes that an explicit publish delivered to the feed. That is the same local-state/feed disagreement bob-cli-bq fixed for pending retries. After bq, retries and auto-publish mark the manifest but explicit publish does not, so the flag is inconsistent by path. Low severity today: nothing in sase-listen reads the manifest `published` field yet (it is only written), so the damage is misleading state for future status checks and tooling, not lost content.

## Notes

[2026-10-25T13:29:36Z · bob-cli-an.6.6.6.5.6.5.5.6.land] Fixed by batch 9 phase bob-cli-an.6.6.6.5.6.5.5.6.2 in sase-listen 9d69f50. publish_any now marks the source manifest after every successful publish in both feed roles, through _mark_published_or_raise. Render auto-publish no longer marks separately, so publish_any is the single owner. A delivery failure leaves published:false with outbox behavior unchanged. A mark failure raises SaseListenError (exit 1, human and JSON); remotely it is queued for publish --pending, locally the hint says to rerun publish. The lander reran tests/test_feedhost.py, test_feed.py, test_cli.py, and test_pipeline.py: 129 passed, including the 7 new success, failure, and mark-failure tests. docs/multi-machine.md was updated. Accepted limitation: a local render auto-publish mark failure surfaces as an 'Auto-publish skipped: delivered but ...' warning. It is visible and repairable, and before the fix that path crashed render.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-c1: sase-listen explicit publish never marks the source library manifest published [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.2][1] | Need target task details for listen-explicit-publish | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.land][2] | Confirm target task closures and new follow-up statuses after landing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.land.md

<!-- sase:referenced-by:end -->
