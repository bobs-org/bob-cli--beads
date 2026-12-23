# Bead: bob-cli-159 — Name athena and apollo in notes.servers and verify the first queued change

[Bead Pages](../README.md) / bob-cli-159

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13q.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 13:51:35 EST

## Description

The note queue from epic bob-cli-13q.1 is built, tested and off. This task names the
servers, which is what makes athena and apollo queue, and proves it on the real hosts.
Follow "Turning it on" in bob-cli docs/vault-git-sync.md.

It is blocked on two things. bob-cli-13r.1 teaches `bob questions` to find a task whose
block ID is still in the queue; without it, an agent on a server cannot answer a question
while its claim waits for the Mac. The landing tale of bob-cli-13q.1 enrolls the Mac.

1. Check that bob on the Mac, athena and apollo contains the bob-cli-13r.1 landing commit.
2. On athena and apollo, `bob vault-sync status` must name the Mac as the enrolled machine
   and list anchor_task, claim_task, refuse_task and insert_reading. If the Mac is not
   enrolled, run `bob vault-sync enroll` there and then `bob vault-sync` twice.
3. Uncomment `notes.servers: [athena, apollo]` in chezmoi home/dot_config/bob/config.yml,
   and correct the comment above it that says it is still off.
4. After that commit has landed, run `chezmoi update -a --force` on every machine.
5. Wait for the next real claim or reference on a server. After the Mac syncs, the change
   must be in the note through a commit that starts with `queue(`, and `pending` must be 0
   on every host. Do not make up a task in the vault for this.

To go back, comment the key out again. The Mac still makes what is on its way.

---

\## Feature proposal

The note queue from epic bob-cli-13q.1 is built, tested and off. This task names the
servers, which is what makes athena and apollo queue, and proves it on the real hosts.
Follow "Turning it on" in bob-cli docs/vault-git-sync.md.

It is blocked on two things. bob-cli-13r.1 teaches `bob questions` to find a task whose
block ID is still in the queue; without it, an agent on a server cannot answer a question
while its claim waits for the Mac. The landing tale of bob-cli-13q.1 enrolls the Mac.

1. Check that bob on the Mac, athena and apollo contains the bob-cli-13r.1 landing commit.
2. On athena and apollo, `bob vault-sync status` must name the Mac as the enrolled machine
   and list anchor_task, claim_task, refuse_task and insert_reading. If the Mac is not
   enrolled, run `bob vault-sync enroll` there and then `bob vault-sync` twice.
3. Uncomment `notes.servers: [athena, apollo]` in chezmoi home/dot_config/bob/config.yml,
   and correct the comment above it that says it is still off.
4. After that commit has landed, run `chezmoi update -a --force` on every machine.
5. Wait for the next real claim or reference on a server. After the Mac syncs, the change
   must be in the note through a commit that starts with `queue(`, and `pending` must be 0
   on every host. Do not make up a task in the vault for this.

To go back, comment the key out again. The Mac still makes what is on its way.


The note queue from epic bob-cli-13q.1 is built, tested and off. This task names the
servers, which is what makes athena and apollo queue, and proves it on the real hosts.
Follow "Turning it on" in bob-cli docs/vault-git-sync.md.

It is blocked on two things. bob-cli-13r.1 teaches `bob questions` to find a task whose
block ID is still in the queue; without it, an agent on a server cannot answer a question
while its claim waits for the Mac. The landing tale of bob-cli-13q.1 enrolls the Mac.

1. Check that bob on the Mac, athena and apollo contains the bob-cli-13r.1 landing commit.
2. On athena and apollo, `bob vault-sync status` must name the Mac as the enrolled machine
   and list anchor_task, claim_task, refuse_task and insert_reading. If the Mac is not
   enrolled, run `bob vault-sync enroll` there and then `bob vault-sync` twice.
3. Uncomment `notes.servers: [athena, apollo]` in chezmoi home/dot_config/bob/config.yml,
   and correct the comment above it that says it is still off.
4. After that commit has landed, run `chezmoi update -a --force` on every machine.
5. Wait for the next real claim or reference on a server. After the Mac syncs, the change
   must be in the note through a commit that starts with `queue(`, and `pending` must be 0
   on every host. Do not make up a task in the vault for this.

To go back, comment the key out again. The Mac still makes what is on its way.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-159: Name athena and apollo in notes.servers and verify the first queued change [open]"]
```
