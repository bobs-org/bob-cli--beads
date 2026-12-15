# Bead: bob-cli-8i — Add the Saved Template (template shelf) glossary term

[Bead Pages](../README.md) / bob-cli-8i

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-8b.land` · **Size:** small
**Created:** 2026-10-16 11:55:38 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-8h][1] | Decision-record half of the same bob-cli-8b memory follow-up; link the glossary term to it |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8h/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-8b.2 note #2, bob-cli-8b.3 note #2, and bob-cli-8b.5 note #2 (epic bob-cli-8b, plan plan:202610/saved_capture_templates.md). The epic's auto decision `memory_saved_template_glossary = no` skipped this strand, so no memory was changed in the epic. This bead is the glossary half; the decision record is bob-cli-8h. Small: one fully specified term from the accepted plan.

---

\## Memory update

- **Path:** `glossary/saved-template.md`

Add a glossary strand `glossary:saved-template` (alias: template shelf) with `/sase_memory_write`: a template block (the `@@template:` definition lines, never rows) that bob saved after a successful real `@@template:` capture, stored in bob's per-machine shelf at `$XDG_STATE_HOME/bob-cli/capture/templates.json` (override `BOB_CAPTURE_TEMPLATES_FILE`, capped by `capture.max_saved_templates`), and reused through Bob Mac Capture's Control-T shelf or `bob capture-templates`. Link `[[bulk-capture]]` (and `[[capture]]`), and once bob-cli-8h lands, `[[decisions:saved-templates-are-checked-out]]`.

## Notes

[2026-11-01T00:30:05Z · bob-cli-ey.1.1.5] bob-cli-ey.1.1.5 (cli-directives): the old template header form is gone. The `%t` directive on the draft's first item replaced it (`template_directive_misplaced` replaced `template_header_misplaced`; the `template_header` span is now a `directive` span with directive=template). Shelf content IDs are unchanged (canonical text already excluded the header), and `bob capture-templates show` / the `draft` field now render the definition with " %t" appended to its first line, then a blank line. Reword any text here that still says "@template:" to "%t".

[2026-11-17T16:10:54Z · 1dh] 2026-11-17 triage (re-scope): templates are now spelled %t, not the older template-route spelling; write the glossary term against %t.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-8i: Add the Saved Template (template shelf) glossary term [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-bp.land][2] | Mirror the format of a prior skipped-glossary-term memory task | 1 |
| read-by | [agent:bob-cli-ey.1.1.5][3] | Need status and template mentions to decide whether to add a note | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-bp.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ey.1.1.5/README.md

<!-- sase:referenced-by:end -->
