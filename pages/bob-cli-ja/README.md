# Bead: bob-cli-ja — Spaced . and ; alias fallbacks fire inside record key:: values, where Bob opens no picker and writes a stray \* or @

[Bead Pages](../README.md) / bob-cli-ja

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-j6.land--2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-j6.land.md) · **Size:** large
**Created:** 2026-11-09 15:05:30 EST · **Closed:** 2026-11-18 01:41:10 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-j6][1] | The j6 epic introduced the . -> & and ; -> * fallbacks; ir.land recorded this as DISCOVERED ISSUE note #3 on it |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-j6/README.md

<!-- sase:links:end -->

## Description

The completion-gated . -> & and ; -> * fallbacks (expand_dot_dependency_alias,
expand_semicolon_blocked_task_alias, expand_modifier_fallback_alias in
src/native/capture_language/rewrite.rs) and the earlier . -> @ route_after_text
fallback do not know a bullet under an @dir/ record item is an opaque record field
value, so they rewrite there although no picker would open.

---

\## Bug

- **Location:**
  `src/native/capture_language/rewrite.rs::expand_modifier_fallback_alias (and the route_after_text fallback)`

Needs a built `bob` that includes bob-cli-j6 (commit 0f31c592 or later); no vault is needed for the rewrite. The draft is 38 bytes, so `-c 38` puts the cursor at its end:

    printf 'Ninja Sushi @eat/\n- category:: sushi ;' | bob capture-rewrite -f json -c 38
    # text: 'Ninja Sushi @eat/\n- category:: sushi *'   rule expand_sigil_alias, alias blocked_task
    printf 'Ninja Sushi @eat/\n- category:: sushi .' | bob capture-rewrite -f json -c 38
    # text: 'Ninja Sushi @eat/\n- category:: sushi @'   rule expand_sigil_alias, alias route_after_text

Reproduced independently by the bob-cli-j6 lander with a bob built after the j6 Rust commits, matching bob-cli-ir.land's DISCOVERED ISSUE note #3 on bob-cli-j6. With a records config `restaurant` (dir `eat`), bob-cli-ir.land reports `bob capture-complete -c END` on the same draft with a trailing `&` instead of `;` returns context `record_value` and opens no picker, so the rewrite breaks its own gate rule (only where a bare sigil would open a picker). That capture-complete half was not re-run here, since it needs a records-configured vault.

Rare (a space then `.` or `;` typed inside a `key::` value of a record item), and the Mac fast-key escape restores the typed literal, but the stored field value can gain a stray `*` or `@`. Fix direction from the report: suppress the spaced-alias fallbacks inside first-level `key::` value bullets of record items (the Mac already has the `record_value` context from capture-complete, or capture-rewrite learns the record route shape). Record values have been opaque since bob-cli-ir.6 07ff3bf0. Surfaced during the Record Notes landing; filed by the bob-cli-j6 lander when closing the epic, since the DISCOVERED ISSUE note on j6 would otherwise lose its owner.

---

\## Bug

- **Location:** `src/native/capture_language/rewrite.rs::expand_modifier_fallback_alias (and the route_after_text fallback)`

Needs a built `bob` (no vault needed for the rewrite):

    printf 'Ninja Sushi @eat/\n- category:: sushi ;' | bob capture-rewrite -f json -c 37
    # text: 'Ninja Sushi @eat/\n- category:: sushi *'   rule expand_sigil_alias, alias blocked_task
    printf 'Ninja Sushi @eat/\n- category:: sushi .' | bob capture-rewrite -f json -c 37
    # text: 'Ninja Sushi @eat/\n- category:: sushi @'   rule expand_sigil_alias, alias route_after_text

(`-c` is the byte length of the draft.) Reproduced independently by the bob-cli-j6 lander on master 4321fd70's tree with a freshly built bob, matching bob-cli-ir.land's DISCOVERED ISSUE note #3 on bob-cli-j6. With a records config `restaurant` (dir `eat`), `bob capture-complete -c END` on the same draft with a trailing `&` instead of `;` reports context `record_value` and opens no picker, so the rewrite's own gate rule (only where a bare sigil would open a picker) is violated.


Rare (a space then `.` or `;` typed inside a `key::` value of a record item), and the Mac fast-key escape restores the typed literal, but the stored field value can gain a stray `*` or `@`. Fix direction from the report: suppress the spaced-alias fallbacks inside first-level `key::` value bullets of record items (the Mac already has the `record_value` context from capture-complete, or capture-rewrite learns the record route shape). Record values have been opaque since bob-cli-ir.6 07ff3bf0. Surfaced during the Record Notes landing; filed by the bob-cli-j6 lander when closing the epic, since the DISCOVERED ISSUE note on j6 would otherwise lose its owner.

## Notes

[2026-11-18T06:41:10Z · bob-cli-n5.land] Fixed by bob-cli-n5.3 (bob-cli 612d1342): capture_language::record::in_record_field_value gates expand_sigil_alias so a spaced . or ; inside a first-level key:: value under a @dir/ record parent stays literal, matching capture-complete's record_value context. Lander verified on master f1d98b7f with a fresh build: printf 'Ninja Sushi @eat/\n- category:: sushi ;' | bob capture-rewrite -f json -c 38 -> changed:false (was *), same for '.' (was @); ordinary 'Buy milk ;' still rewrites to * . cargo test --lib capture_language::tests::rewrite 96/96 and capture_complete::tests::records 44/44 (incl. record_value parity), sase tool run check succeeded.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ja: Spaced . and ; alias fallbacks fire inside record key:: values, where Bob opens no picker and writes a stray * or @ [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-j6.land--2][1] | Verify the created bug bead body before correcting the repro byte length | 2 |
| read-by | [agent:bob-cli-my.land][2] | Re-triage record-value corruption candidate and all notes for next five-task epic | 1 |
| read-by | [agent:bob-cli-n5.3][3] | Need scope and notes for record-literals phase | 1 |
| read-by | [agent:bob-cli-n5.5][4] | Check prior task status | 1 |
| read-by | [agent:bob-cli-n5.land][5] | Need task scope and notes to verify the epic resolved it | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-j6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-my.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-n5.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-n5.5/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n5.land.md

<!-- sase:referenced-by:end -->
