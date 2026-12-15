# Bead: bob-cli-ke — Cycler Task-Link close stays pending \>30 s without opening the successor picker in a freshly launched scratch Obsidian

[Bead Pages](../README.md) / bob-cli-ke

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-k7.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-k7.land/README.md) · **Size:** large
**Created:** 2026-11-11 12:22:47 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-k7][1] | Keep-moving marks epic whose real-vault audit (k7.6) observed the stalled close; its ⏭ mark promises the picker this bead must make open |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-k7/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-k7.6 note #2 (PROPOSED FOLLOW-UP), triaged by the bob-cli-k7 land agent.

During the k7.6 real-vault audit (isolated scratch Obsidian 1.15.0 under xvfb-run, scratch clone of the Bob vault at snapshot d5d358c4, synced bob-plugins: task-status-cycler 1.49.0, bob-ledger-tools 1.110.0, bob-navigation-hotkeys with api.successors v4 and pick present), the cycler's Task-Link close `handleActiveTaskBlockLinkOpenDone` on `[[job_email_recruiters#^bryan-stephen-luzern-risk]]` completed the task and the ledger row was struck. But the close promise was still `{pending: true}` after 30 s, and `successors.pick` was never called, so the `Keep ‹job_email_recruiters› moving` picker never opened. Audit artifact: file:explicit:f5ddb7ad06ac2f48744b7d06 (picker.closeResult pending, pickerModels []).

The plan side is correct. On the same scratch vault, `bob capture --dry-run` and the rendered ⏭ 4 mark agree on the four-row identity set. A new node test drives the identical close through the real wiring with a fake nav picker and opens exactly that 4-row group: `KM33: Ctrl+Enter on the screenshot link opens a 4-row Keep group and Esc writes nothing` in bob-plugins scripts/test-task-status-cycler-keep-moving.cjs, added in the k7 landing. So the stall is somewhere between `finalizeClosedTasks` → `planAndApplySuccessorsNow` and the picker call, in a real, freshly launched Obsidian.

Unconfirmed suspects, in plugins/task-status-cycler/src/137-plugin-successor-project.js:
- `buildSuccessorPool` falling back to `readSuccessorColdDocuments`, a full-vault cold read, while Tasks is not yet Warm in a just-launched Obsidian. X carries an [id::], so needsDependents is true.
- `readSuccessorRelationInputs` / the relation preflight waiting on ledger-tools' relation index, since relations.successor_labels is configured.
- An earlier queued mutation holding `referenceMutationQueue`.

Note that the strike may come from reference retirement inside finalizeClosedTasks, not from the post-finalize strike. That would mean planAndApplySuccessorsNow returned and the wait is later, in presentSuccessorModel or the notice.

First establish whether this reproduces in Bryan's warm, long-running Obsidian; it may be specific to a cold, just-launched scratch instance. If it reproduces anywhere real, a Ctrl+Enter whose successor picker appears 30 s+ late (or never) is a user-visible defect for every close that plans successors, not only keep-moving.

---

\## Bug

- **Location:** `bob-plugins plugins/task-status-cycler/src/137-plugin-successor-project.js planAndApplySuccessorsNow (via 130-plugin-references.js finalizeClosedTasks, 160-plugin-completion.js handleActiveTaskBlockLinkOpenDone)`

Build an isolated scratch vault from a clone of the Bob vault (never ~/bob), sync bob-plugins into it, and launch Obsidian under `xvfb-run -a` with Tasks `taskFormat: dataview`. The bob-plugins harness `scripts/obsidian-keep-moving-marks-e2e{,-lib}.cjs` shows the launch pattern. Open today's daily note, place the cursor on a live Task Link into a leaf project with Ready/Next residents (e.g. job_email_recruiters at snapshot d5d358c4), and run the cycler's Task-Link close (Ctrl+Enter / handleActiveTaskBlockLinkOpenDone). Observe whether `api.successors.pick` is called and whether the close promise settles within 30 s. Instrument planAndApplySuccessorsNow phases with timestamps to locate the stall.


A Ctrl+Enter whose successor picker opens 30 s+ late or never would hide every successor offer (hand-offs, relation successors, keep-moving) for that close; so far observed only in a cold scratch Obsidian.

## References

- file:explicit:f5ddb7ad06ac2f48744b7d06

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ke: Cycler Task-Link close stays pending &gt;30 s without opening the successor picker in a freshly launched scratch Obsidian [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6i.mus][1] | Review task beads to identify real bugs for ranked epic list | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.mus/README.md

<!-- sase:referenced-by:end -->
