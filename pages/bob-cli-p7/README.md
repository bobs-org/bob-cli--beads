# Bead: bob-cli-p7 — bob capture -f json omits code for orphaned\_nested\_bullet, empty\_child\_after\_markers, and malformed invalid\_child\_line

[Bead Pages](../README.md) / bob-cli-p7

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-on.6.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-on.6.1.land.md) · **Size:** small
**Created:** 2026-11-21 21:49:06 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-on.6.1.2][1] | Proposed this follow-up (note #3) and added the coded req_* refusals plus the dry-run/capture-parse parity test this fix should extend |
| related | [bead:bob-cli-xg][2] | Same orphaned_nested_bullet code, missing on the bob capture -f json side |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-on/bob-cli-on.6.1.2.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-xg/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-on.6.1.2 (PROPOSED FOLLOW-UP note #3), triaged by the bob-cli-on.6.1 land agent. bob capture's JSON error output carries no `code` for three generic child-line structural errors that capture-parse already codes.

---

\## Bug

- **Location:** `src/native/capture_language/item.rs (CaptureItemParseError child-line errors) and the capture code_for_message tables`

Against a vault with `work.md` (any content), run `bob capture --dry-run -f json -- "<draft>"` and `bob capture-parse -f json -- "<draft>"`:

- `@work T\n  - orphan nested` → capture JSON has no `code` (message "…is a nested bullet but has no preceding first-level authored…"); capture-parse reports `orphaned_nested_bullet`.
- `@work T\n- ok\n   - odd indent` → capture JSON has no `code` ("…must be a column-zero bullet or a two-space nested bullet…"); capture-parse reports `invalid_child_line`.
- `@work T\n- note\n  - nn\n    - deep` (level 3 under a note, the requirement-hint path) → capture JSON reports `code: invalid_child_line`, as expected.

Reproduced on master 3ce97d73. The generic child-line errors in the main item path (`capture_language/item.rs` → `CaptureItemParseError`, plus the `code_for_message` tables in `capture/`) still carry no code, so `empty_child_after_markers`, `orphaned_nested_bullet`, and malformed-line `invalid_child_line` are uncoded in `bob capture -f json` while `capture-parse` codes them. Fix: route these through `coded(...)` with the same codes `capture-parse` emits and add a dry-run/capture-parse code-parity case for each (extend `tests/cli/capture/reqs_refusals.rs::dry_run_and_capture_parse_agree_on_codes_and_depths` or a sibling).


Clients that branch on `bob capture -f json` `code` (Bob Mac Capture's submit/preview error handling, scripts) cannot tell these structural errors apart and the dry-run/capture-parse parity the requirement-bullets work established covers only the req codes. Pre-existing; not caused by bob-cli-on.6.1.

## Notes

[2026-11-22T02:49:21Z · bob-cli-on.6.1.land] Also verified: '@work T\n- [ ] \n  - child' (empty requirement with children) → bob capture JSON has no code while capture-parse reports empty_child_after_markers. All three named codes are uncoded in bob capture JSON on 3ce97d73.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-p7: bob capture -f json omits code for orphaned_nested_bullet, empty_child_after_markers, and malformed invalid_child_line [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:g4--code][1] | Compare the full-check capture output failures with this structured capture diagnostic task. | 1 |
| read-by | [agent:research.6i.grk][2] | Verify remaining small/medium product-bug candidates | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.g4.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md

<!-- sase:referenced-by:end -->
