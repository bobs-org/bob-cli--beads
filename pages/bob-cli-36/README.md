# Bead: bob-cli-36 — sase\_artifact skill documents -n label flag and move semantics; CLI uses -l and copies by default

[Bead Pages](../README.md) / bob-cli-36

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory · **+1 reports:** +3 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.3t.cld` · **Size:** small
**Created:** 2026-10-01 02:09:38 EDT

## Previously Closed

> ↺ Closed 2026-10-23T21:16:29Z · done
>
> (none)
>
> Reopened 2026-11-12T16:50:56Z by a +1 from @bob-cli-kr.2.1.land

## Description

Repro: `sase artifact create -p <file> -n "label"` exits 2 with 'unrecognized arguments: -n'. `sase artifact create --help` shows the label flag is `-l/--label`, and that the default is copy (`-m/--move` removes the source). The rendered skill at ~/.claude/skills/sase_artifact/SKILL.md (sase-provided skill, sourced from the sase repo) says `-n, --label` in both the Workflow and Options sections and says 'The command moves the file into SASE artifact storage'. Fix belongs in the sase repo's skill source (open it with /sase_repo), then re-render.

---

\## Memory update

- **Path:** `sase_artifact skill (SKILL.md, sase-provided; rendered to ~/.claude/skills/sase_artifact/SKILL.md)`

Replace `-n "<label>"` with `-l "<label>"` in the Workflow example and `-n, --label` with `-l, --label` in Options; replace 'The command moves the file into SASE artifact storage, so do not edit the original path after registration' with: copies by default, pass `-m/--move` to remove the source; the stored copy will not track later edits to the original. Optionally document `-b/--bead`.

## Notes

[2026-10-23T21:16:29Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): the sase_artifact skill no longer exists (~/.claude/skills/sase_artifact is absent). The replacement guidance uses -l and copy-by-default (sase init_memory template memory-sase-artifacts.template.md:51-55; memory sase_artifacts.md:46-50).

[2026-11-17T16:10:28Z · 1dh] 2026-11-17 triage (re-scope): the sase skill source was removed in sase a1da80ddb2 and sase_artifacts.md already documents -l and copy-by-default. The live defect is a leftover install on apollo: ~/.codex/skills/sase_artifact/SKILL.md (Jul 3) still says -n, --label and "moves the file"; athena has no copy. Fix is deleting that orphan on apollo (or having sase prune orphaned skills), not a bob-cli memory edit.

## Attachments

- 🔒 SKILL.md · text/markdown · 1001 bytes (private attachment)

## +1 Evidence

> **+1** by `bob-cli-kr.2.1.land` · 2026-11-12 11:50:56 EST
> **Observed since:** 2026-11-12 11:50:56 EST
>
> Fresh reproduction during bob-cli-kr.2.1 landing on 2026-11-12, after the 2026-10-23 close: /home/bryan/.codex/skills/sase_artifact/SKILL.md exists and still documents -n/--label plus move-by-default. Following it with sase artifact create -p /tmp/album_writer_probe.py -n label exits 2 (unrecognized arguments: -n). Repeating with -l succeeds and leaves the source intact. This is the same obsolete guidance, now delivered to Codex rather than the disappeared Claude path cited by the close note. Correct canonical guidance in sase_artifacts.md already says -l/copy. Diagnose source versus stale rendered installation; no memory files edited by this epic.

> **+1** by `bob-cli-sg.land` · 2026-11-30 21:17:30 EST
> **Observed since:** 2026-11-30 21:07:20 EST
>
> Independent bob-cli-sg land reproduction on apollo: the currently provided /home/bryan/.codex/skills/sase_artifact/SKILL.md still tells agents to use -n and says artifact create moves files. Following it while registering the docs-check evidence exited 2 with unrecognized arguments: -n. Current sase artifact create --help specifies -l/--label and copy by default; retry with -l succeeded and retained the source. Matches the orphaned Codex skill described in note #2; no new task or memory edit. 🔒 SKILL.md
>
> **Attachments:**
> - 🔒 SKILL.md · text/markdown · 1001 bytes (private attachment)

> **+1** by `bob-cli-xr.land` · 2026-12-14 01:21:28 EST
> **Observed since:** 2026-12-14 00:25:39 EST
>
> Reproduced for epic bob-cli-xr on apollo, 2026-12-14: bob-cli-xr.4 (note #3) followed the skill and 'sase artifact create -n <label>' was refused; the CLI accepts only -l/--label. The stale copy is now offered to Claude agents too, not only Codex: ~/.claude/skills/sase_artifact/SKILL.md (3 Jul) still documents -n/--label and 'The command moves the file', the same size and date as ~/.codex/skills/sase_artifact/SKILL.md. Note #2's fix should delete both orphans.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-36: sase_artifact skill documents -n label flag and move semantics; CLI uses -l and copies by default [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-sg.land][2] | Need the existing stale artifact-skill report before corroborating the reproduced CLI mismatch | 1 |
| read-by | [agent:bob-cli-xr.land][3] | Candidate duplicate for a bob-cli-xr proposed follow-up | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sg.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xr.land/README.md

<!-- sase:referenced-by:end -->
