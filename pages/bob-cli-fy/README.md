# Bead: bob-cli-fy — bob plugins sync keeps refusing dirty agent deploys after their content is committed to master

[Bead Pages](../README.md) / bob-cli-fy

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-fl.6.1.land` · **Size:** large
**Created:** 2026-11-02 12:03:07 EST · **Closed:** 2026-11-04 17:12:52 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-cu][1] | Introduced the protection whose provenance check this task must refine without weakening |
| related | [bead:bob-cli-e4][2] | Per-instance reconcile of the same dirty-deploy refusal; recurred 2026-11-02 |
| related | [bead:bob-cli-mv][3] | prior closed instance of the same dirty-deploy refusal; this task carries the ancestry-based landed check direction |

_Plus 11 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-cu/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-e4/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-mv/README.md

<!-- sase:links:end -->

## Description

Agents that change bob-plugins run `bob plugins sync` from their linked checkout as the
repo's AGENTS.md requires, but SASE commits their edits only after the turn ends. Every
such deploy therefore stamps `.bob-deploy.json` with `"dirty": "dirty"` and the agent
workspace's `source_root`. From then on, every later sync from any other checkout
(including the default clean master checkout) refuses that plugin ("deployed from
uncommitted build ... HEAD ancestry cannot prove inclusion"). The refusal persists after
the dirty content is committed and merged, so it outlives the edit that caused it.

Observed instances (each needed a land agent to prove inclusion by hand and force-sync):
- bob-cli-e4: bob-navigation-hotkeys and task-status-cycler (bob-cli_12, then bob-cli_16).
  This recurred on 2026-11-02 from bob-cli_21 at 7dbbb6d (+1 recorded on bob-cli-e4).
- bob-cli-fd.2 and bob-cli-ey.6 phase notes: sync refused because another workspace had an uncommitted build.
- bob-cli-fl.6.1.4 and bob-cli-fl.6.1.5: bob-ledger-tools refused. The vault holds a dirty
  bob-cli_14 build on 3bab3c0 (2026-11-02T11:43Z). The bob-cli-fl.6.1 land agent showed its
  `styles.css` equals commit 3a2b03b and its `main.js` equals 3a2b03b's minus the
  concurrently landed 7a647e8. The content was on master hours later, but sync still refused.

Possible remediation (needs design): treat a dirty deploy as included when its recorded
managed-file hashes match blobs reachable from the source HEAD, or when every
differing hunk is accounted for by later commits. Alternatively, have SASE's post-turn
commit re-stamp the deploy provenance. Whatever the fix, the protection from bob-cli-cu
must not overwrite a genuinely uncommitted build.

---

\## Bug

- **Location:** `src/native/plugins/deploy.rs (dirty-deploy provenance refusal) + agent sync-before-commit workflow`

1. In a SASE agent workspace, edit a bob-plugins fragment in the linked checkout, run `npm run build` and `bob plugins sync` (stamp records dirty + that workspace's source_root).
2. Let SASE commit and push the edit after the turn.
3. From any other checkout (for example `bob plugins sync -n` using the default /home/bryan/projects/github/bobs-org/bob-plugins on master), observe `refusing to overwrite plugin <id> deployed from uncommitted build at <other workspace>` even though master contains the content.
Live on apollo 2026-11-02: `bob plugins sync -n` refuses bob-ledger-tools (bob-cli_14 @3bab3c0), bob-navigation-hotkeys and task-status-cycler (bob-cli_21 @7dbbb6d).


Vault plugins silently stay stale after landed work (Bryan runs old builds) until a land agent force-syncs; every multi-agent plugin epic pays manual provenance proofs.

## Notes

[2026-11-04T22:12:52Z · bob-cli-h8.2] plugin-sync-proof landed: clean checkout overwrites another checkout/host dirty deploy without --force when one commit reachable from HEAD holds the stamped bundle byte for byte (500-commit rev-list, single cat-file --batch session, per-file matches from different commits still refuse, digest mismatch still refuses). Unit: 49 lib plugins tests incl 4 new proof/mixed/unmatched/digest cases green; CLI: 28 plugins tests incl new proof table+JSON test green. Live athena: dry-run named inclusion proof d187f53 for both dirty plugins, real sync copied without --force, bob plugins list now 8/8 synced. Apollo still 6/8 drift on old bob 0.4.0 (ledger-tools + nav-hotkeys dirty from bob-cli_23 @1dc272a); its ledger bundle matches f392c88 reachable from HEAD, so the land agent clears it with the new bob. e4 left open for the land agent.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-fy: bob plugins sync keeps refusing dirty agent deploys after their content is committed to master [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-h8.2][1] | Need fy and e4 details for plugin-sync-proof phase | 1 |
| read-by | [agent:bob-cli-h8.land][2] | Check status of task beads the epic was meant to close | 1 |
| read-by | [agent:bob-cli-os.land][3] | Candidate duplicate for os.10 dirty-checkout inclusion-proof follow-up | 2 |
| read-by | [agent:bob-cli-r8.2][4] | need clean-incoming gate rationale for pb fix | 1 |
| read-by | [agent:bob-cli-r8.land][5] | Verify original inclusion-proof rationale and guard contract | 1 |
| read-by | [agent:eo.f0--code][6] | Need candidate duplicate report for deploy-wedge task | 1 |
| read-by | [agent:research.3b.cdx][7] | Recheck final selected task statuses before writing ranked report | 2 |
| read-by | [agent:research.3b.final][8] | Verify current state, notes, and policy questions of top candidate beads for the consolidated ranking | 1 |
| read-by | [agent:research.3b.grk][9] | Audited read of the ten ranked ready task beads before writing the impact report | 2 |
| read-by | [agent:research.3b.mus][10] | research top beads needs bead detail for ranking | 1 |
| read-by | [agent:research.53.gem][11] | Understand recurring dirty-deploy refusal bug | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-os.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-r8.2/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-r8.land.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.eo.f0.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.final/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.grk/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.mus/README.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.53.gem/README.md

<!-- sase:referenced-by:end -->
