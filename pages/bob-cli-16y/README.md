# Bead: bob-cli-16y — A note under a named task that links to a task above it panics in debug bob and reports that task twice in release

[Bead Pages](../README.md) / bob-cli-16y

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15m.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.land/README.md) · **Size:** small
**Created:** 2026-12-25 13:12:52 EST

## Description

Root cause: in src/native/capture/plan.rs, the SubBullet arm builds its TaskBlockRef from details.parent_line, the parent's line before the capture lands. The relation adds a LINKED FROM line under a task higher in the same note, which moves the parent down one line. dependency_block_refs go through relocate_task_block_refs; the sub-bullet's own ref does not. Likely fix: relocate that ref the same way, so both refs merge into one block.

---

\## Bug

- **Location:** `src/native/capture/plan.rs, CaptureKind::SubBullet arm of task_block_refs (debug_assert 'sub-bullet parent missing in post-state', line 8897 at 77eacbfde)`

In a scratch vault, write tasks.md with '- [ ] #task Source ^source' and then '- [ ] #task Owner ^owner'. Run: bob capture -d -f json -- 'Note @tasks+owner ~tasks:source'. A debug build panics. The release build 0.10.0+253.g5284715 answers, but task_blocks lists Owner twice, once with role sub_bullet and once with relation_source. Linking to a task below Owner gives one block with both roles.

Debug builds and tests cannot cover this draft. In release the vault text is right, but clients get the same task card twice.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-16y: A note under a named task that links to a task above it panics in debug bob and reports that task twice in release [open]"]
```
