# Bead: bob-cli-22 — replacement\_inode\_prevents\_write fails consistently in this sandbox (inode reuse)

[Bead Pages](../README.md) / bob-cli-22

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0kj--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0kj.md) · **Size:** small
**Created:** 2026-09-14 10:15:38 EDT · **Closed:** 2026-10-23 17:16:22 EDT

## Description

native::task_status_hooks_write::tests::replacement_inode_prevents_write fails consistently (100% reproducible, not intermittent) in the bob-cli-ws10 sandbox workspace. The test's before_preflight hook deletes then recreates vault/one.md with the same bytes inside apply_plan(), expecting the preflight dev/ino identity recheck to detect the swap and fail with ReasonCode::VaultChanged. Instead apply_plan succeeds and writes the file. Likely root cause: this sandbox's temp-dir filesystem (under /home/bryan/.cache/sase/tmp/...) immediately reuses the same inode number for a delete+create in the same directory, so FileIdentity's ino comparison in task_status_hooks_write.rs sees no change and the conflict goes undetected. Discovered while implementing the task-status-hooks retry-timeout plan (sase/repos/plans/202609/task_status_hooks_retries.md) running 'just all'; unrelated to that feature. Needs investigation into whether the test should assert something filesystem-portable (e.g. force distinct inodes, or detect+skip on filesystems with fast inode reuse) or whether this points at a real robustness gap in the preflight identity check on such filesystems.

---

\## CI failure

- **Node:** `native::task_status_hooks_write::tests::replacement_inode_prevents_write`

Confirmed via git stash on unmodified master @ 2254336: cargo test --lib native::task_status_hooks_write::tests::replacement_inode_prevents_write -- --test-threads=1 fails 100% of 5 consecutive runs, both before and after my unrelated changes. It is environment-specific (inode reuse on this sandbox's temp filesystem), not intermittent.

## Notes

[2026-10-23T21:16:22Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander, 2026-10-23): fixed by 95629dbd. When the inode is reused, the test now makes the file read-only, and FileIdentity compares mode (src/native/task_status_hooks_write/tests.rs:324-355, model.rs:53-71). replacement_inode_prevents_write passes in the lander's just check on 134016ce.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-22: replacement_inode_prevents_write fails consistently in this sandbox (inode reuse) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.31.cld][2] | Survey ready beads to assess loopable unattended work for a token-budget research report | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.31.cld/README.md

<!-- sase:referenced-by:end -->
