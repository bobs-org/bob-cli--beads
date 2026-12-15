# Bead: bob-cli-cm — SASE research-file hook: stop hash-suffixed ref stems from dodging dedupe and choose -f overwrite or -f

[Bead Pages](../README.md) / bob-cli-cm

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-c9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-c9.land/README.md) · **Size:** large
**Created:** 2026-10-26 12:54:55 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-y8][1] | bob-cli-cm built the bob_research_capture adapter, whose bob ref show pre-check is the call that panics here |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-y8/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Stop the SASE research-file hook from creating duplicate references, and give it a deliberate recapture choice. The live-vault survey in research:202610/ref_create_recapture_modes/ref_create_recapture_modes.md found five `ref/chat/*-<12 hex>.md` duplicates: the hook derives Markdown stems that include the artifact id hash, so a re-published report gets a new stem and dodges `bob ref create`'s title/stem dedupe. Possible fix (from plan:202610/ref_create_force_recapture.md, phase record): strip the artifact id when deriving the stem, then use the new recapture modes from bob-cli-c9 — `bob ref create <md> -f overwrite` while the earlier capture is still unread (ready with 0 highlights; bob already prints `hint: <stem> is still ready with 0 highlights; -f overwrite would replace it instead`), otherwise bare `-f` to add a `<root>__vN` reading. Also decide how to fold the five existing hash-suffixed duplicates (e.g. `bob ref rename` into one family or archive). Spans bob-cli (stem derivation if it lives there) and chezmoi (the hook script).


bob-cli-c9 shipped the -f reread/overwrite modes the hook would use, but its plan scopes the hook change out (proposed follow-up from the record phase, bob-cli-c9.6 note 2) because it spans the chezmoi hook and needs its own design for existing duplicates.

## Notes

[2026-10-27T15:01:32Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land] BATCH-17 LANDER (bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6): root cause fixed and deployed; the fold of the five existing duplicates is still pending, so this task stays open. Phase .3 (chezmoi 10e9f1d2, hook_dedupe=implement) adds ~/bin/bob_research_capture: a hash-free stable stem, plus -f overwrite while the earlier capture is still ready with 0 highlights, otherwise -f reread. 14 offline bash tests and chezmoi just check pass. Only the hook targets were applied after chezmoi diff confirmed the change. bob-cli-d2's chezmoi 62806ca3 kept that wrapper and raised the timeout to 300 s; d2's lander confirmed command=bob_research_capture live on athena and apollo. Fold proposal (read-only): file:explicit:19e2c6c00fdc72a47b88c967. conditional_launch_admission-ad048d84997e and finalizer_integrity_and_capabilities-460733ec5bb6 should be archived next to their same-title clean counterparts; there is no generic archive command, and a Mac scan must verify. The two __gem rows get hash-strip renames, but rename -d refuses 'not in sync' until a Mac scan runs. finalizer_completion_contracts-9c652d326895 is annotated and linked from sase_final_polish.md: preserve it, and archive it only by coordinated move after Bryan decides the annotation's fate. None of these writes ran: each needs a Bryan-approved /sase_gate turn, and three need the Mac.

[2026-11-17T16:12:52Z · 1dh] 2026-11-17 triage: the root cause is fixed (chezmoi 10e9f1d2), but all five hash-suffixed duplicates are still in the vault's ref/chat/.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-cm: SASE research-file hook: stop hash-suffixed ref stems from dodging dedupe and choose -f overwrite or -f [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1lv--code][1] | Compare the ref rename not-in-sync report for a semantic duplicate | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land][2] | Batch-17 lander: need target task description before closing it | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land][3] | Lander: rank successor batch-17 candidates | 1 |
| read-by | [agent:research.3b.cld][4] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1lv.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
