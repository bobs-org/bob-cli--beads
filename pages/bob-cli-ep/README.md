# Bead: bob-cli-ep — Capture \`#\<type\>\` replaces the \`t:\<type\>\` task-type marker

[Bead Pages](../README.md) / bob-cli-ep

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.be` · **Assignee:** `bob-cli-ep.land`
**Created:** 2026-10-30 15:04:29 EDT · **Closed:** 2026-10-31 10:23:03 EDT
**Plan:** [202610/capture\_hash\_type\_marker.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/capture_hash_type_marker.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/capture_hash_type_marker.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202610/capture_hash_type_marker.md

<!-- sase:links:end -->

## Description

Typing `#fix` at either edge of any capture line, or right after `@route^id` or a marker-only `@route+id`, types the task the item creates or targets. The same Task type menu that `t:` opens today appears. An unconfigured type name is refused before any write with a clear, teaching message, and `t:` is retired.

## Notes

[2026-10-31T14:04:11Z · bob-cli-ep.land] Land review: phases bob-cli-ep.1 (4a95e5b7, d1dd23e2) and bob-cli-ep.2 (bob-mac-capture 9d023bb) verified against the plan and DECISIONS (bare_hash_menu=letter, retire_t=prose, memory_record=no; no memory edited). just check passed on d1dd23e2; spot checks of capture/capture-parse/capture-complete matched the contract. Follow-up triage: no PROPOSED FOLLOW-UP notes on either phase, so nothing was filed. Integration: post-epic commits (gcal, glossary, guides, promotion, wikilink ranker, task-tag-marks) add no t:, legacy #tag, or named @r+id#NAME usage, so nothing to integrate. Remaining epic-caused work: stale completion docs/help for the no-body @route+id# (docs/capture.md ~6463-6467 and ~6530-6533 still describe Pomodoro-name completion there; ~3161 lists toggles as #name literal positions; capture-complete clap help omits the body-text qualifier on task-section completion and the attached @route^id#/@route+id# task_type forms; docs/completion.md omits @route^id#). Planned as a tale that also closes the epic.

[2026-10-31T14:23:03Z · bob-cli-ep.land] Verified phases bob-cli-ep.1 (4a95e5b7, d1dd23e2) and bob-cli-ep.2 (bob-mac-capture 9d023bb) against the plan and DECISIONS (bare_hash_menu=letter, retire_t=prose, memory_record=no); just check passed; capture/capture-parse/capture-complete spot checks matched the contract. No PROPOSED FOLLOW-UP notes, so nothing filed. Post-epic commits needed no integration. Lander tale fixed the stale @route+id# / @route^id# completion docs and help; just docs-check and just check passed.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-ep.1](bob-cli-ep.1.md) | bob-cli \`#\<type\>\` grammar, refusal, completion, and docs | ✓ closed | large | 2026-10-30 | 1 | 2 |
| [bob-cli-ep.2](bob-cli-ep.2.md) | Bob Mac Capture fixtures, tests, and docs for \`#\<type\>\` | ✓ closed | medium | 2026-10-30 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ep: Capture `#&lt;type&gt;` replaces the `t:&lt;type&gt;` task-type marker [closed]"]
    n1["bob-cli-ep.1: bob-cli `#&lt;type&gt;` grammar, refusal, completion, and docs [closed]"]
    n2["bob-cli-ep.2: Bob Mac Capture fixtures, tests, and docs for `#&lt;type&gt;` [closed]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-ep.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-ep.1.md) | [bob-cli-ep.1](bob-cli-ep.1.md) | 2 |
| [bbugyi200.apollo.bob-cli-ep.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-ep.2/README.md) | [bob-cli-ep.2](bob-cli-ep.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-ep.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-ep.land.md) | [bob-cli-ep](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4a95e5b`](https://github.com/bobs-org/bob-cli/commit/4a95e5b78cba78d2b1c13201ccda8736087b7f4a) | feat(capture)!: replace t: type markers with #\<type\> | [bob-cli-ep.1](bob-cli-ep.1.md) | 2026-10-30 19:05:00 EDT |
| bob-cli | [`d1dd23e`](https://github.com/bobs-org/bob-cli/commit/d1dd23e26711a9d80d9591c9ae6c1fd0eeaa5ec8) | fix(capture): finish attached #\<type\> forms, refusal hints, and docs | [bob-cli-ep.1](bob-cli-ep.1.md) | 2026-10-31 09:13:37 EDT |
| bob-mac-capture | [`bob-mac-capture@9d023bb`](https://github.com/bobs-org/bob-mac-capture/commit/9d023bb34a39bbf9ced0144e114eec9b1d6498b8) | feat(mac-capture): type tasks with #\<type\> fixtures, tests, and docs | [bob-cli-ep.2](bob-cli-ep.2.md) | 2026-10-31 09:48:14 EDT |
| bob-cli | [`c7e1f62`](https://github.com/bobs-org/bob-cli/commit/c7e1f62a4e79cbeeb8210d4e751c9e40ed78f70c) | docs(capture): fix stale @route+id# completion help after #\<type\> | [bob-cli-ep](README.md) | 2026-10-31 10:23:28 EDT |
| bob-cli--plans | [`bob-cli--plans@34e7db5`](https://github.com/bobs-org/bob-cli--plans/commit/34e7db51dba7f66b61789a670d58324e3419dc01) | docs(plans): mark capture\_hash\_type\_marker plan done | [bob-cli-ep](README.md) | 2026-10-31 10:24:34 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2x.cdx][1] | Understand the recent hash task type design and implementation before recommending its replacement | 1 |
| read-by | [agent:research.2x.cld][2] | Context on recent #type capture syntax changes for capture-syntax cleanup research | 1 |
| read-by | [agent:research.2x.gem][3] | Understand context of recent #type capture syntax changes | 1 |
| read-by | [agent:research.2x.grk][4] | Need the closed #type epic context and land-review notes before designing drawers and percent directives | 1 |
| read-by | [agent:research.2x.mus][5] | research capture syntax cleanup design context | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.2x.cdx/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.2x.cld/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.2x.gem/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.2x.grk/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.2x.mus/README.md

<!-- sase:referenced-by:end -->
