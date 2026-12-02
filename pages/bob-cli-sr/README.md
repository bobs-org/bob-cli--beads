# Bead: bob-cli-sr — Line-owned %c: the clipboard lands where you type it

[Bead Pages](../README.md) / bob-cli-sr

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.72.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.72.linker.w0.md) · **Assignee:** `bob-cli-sr.land`
**Created:** 2026-12-01 12:12:52 EST · **Closed:** 2026-12-02 17:32:25 EST
**Plan:** [202612/capture\_clip\_line\_owned.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_line_owned.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_clip_line_owned.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_line_owned.md

<!-- sase:links:end -->

## Description

`%c` files the clipboard beneath the line it is typed on, on every line that writes a block, so the screenshot draft (`@bob+gap-time` / `- [ ] Fix issue %c`) and every other note-bearing context just works. Every line that writes nothing refuses honestly and identically in the `%` menu, `capture-parse`, the dry-run preview, and the commit. Bob sends exact preview rows so Bob Mac Capture shows each clip, tinted, exactly where it will land.

## Notes

[2026-12-01T18:37:45Z · bryanbugyi34@gmail.com] The epic lander agent should make sure that the warnings that are shown in the 🔒 c\_directive\_warnings\_i\_think.txt file are fixed before landing.

[2026-12-01T19:03:58Z · bob-cli-sm.land] DISCOVERED ISSUE: After rustfmt-formatting only the default-fit regression file,  still exits at Diff in /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15/src/native/capture/event_conflict.rs:467:
     // Only start captures expose the started Pomodoro headline as task_line.
     // Task and Pomodoro-link captures expose the authored task line instead.
     if item.result.kind == "pomodoro_start" {
[31m-        item.result.task_line = item
[m[31m-            .result
[m[31m-            .task_line
[m[31m-            .replacen(&old_time_range, &fitted_time_range, 1);
[m[32m+        item.result.task_line = item.result.task_line.replacen(
[m[32m+            &old_time_range,
[m[32m+            &fitted_time_range,
[m[32m+            1,
[m[32m+        );
[m     }
     if let Some(destination) = item.result.pomodoro_link_destination.as_mut()
         && let Some(time_range) = destination.time_range.as_mut()
Diff in /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15/src/native/capture_complete/directives.rs:282:
             );
         }
         if token == "%c" && has_other_clip_on_line(request) {
[31m-            disabled = Some(
[m[31m-                "`%c` may appear once per line.".to_string(),
[m[31m-            );
[m[32m+            disabled = Some("`%c` may appear once per line.".to_string());
[m         }
         let mut replacement = if disabled.is_some() {
             String::new()
Diff in /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15/src/native/capture_complete/directives.rs:1256:
             && span.start >= line.start
             && span.end <= line.end
             && (span.start, span.end) != request.field.replacement
[31m-            && request
[m[31m-                .raw_text
[m[31m-                .get(span.start..span.end)
[m[31m-                .is_some_and(|existing| {
[m[32m+            && request.raw_text.get(span.start..span.end).is_some_and(
[m[32m+                |existing| {
[m                     existing == "%c"
                         || (existing.starts_with("%c")
[31m-                            && existing[2..].chars().all(|c| c.is_ascii_digit()))
[m[31m-                })
[m[32m+                            && existing[2..]
[m[32m+                                .chars()
[m[32m+                                .all(|c| c.is_ascii_digit()))
[m[32m+                },
[m[32m+            )
[m     })
 }
 
Diff in /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15/src/native/capture_language/clip_placement.rs:31:
 }
 
 impl ClipRefusal {
[31m-    pub(crate) fn new(
[m[31m-        code: &'static str,
[m[31m-        message: String,
[m[31m-    ) -> Self {
[m[31m-        Self { code, message, rewrite: None }
[m[32m+    pub(crate) fn new(code: &'static str, message: String) -> Self {
[m[32m+        Self {
[m[32m+            code,
[m[32m+            message,
[m[32m+            rewrite: None,
[m[32m+        }
[m     }
 
     pub(crate) fn with_rewrite(
Diff in /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15/src/native/capture_language/clip_placement.rs:43:
         message: String,
         rewrite: DiagnosticRewrite,
     ) -> Self {
[31m-        Self { code, message, rewrite: Some(rewrite) }
[m[32m+        Self {
[m[32m+            code,
[m[32m+            message,
[m[32m+            rewrite: Some(rewrite),
[m[32m+        }
[m     }
 }
 
Diff in /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15/src/native/capture_language/clip_placement.rs:412:
 mod tests {
     use super::*;
 
[31m-    fn descriptor_for(kind: CaptureKind) -> (CaptureKind, ClipDescriptor<'static>) {
[m[32m+    fn descriptor_for(
[m[32m+        kind: CaptureKind,
[m[32m+    ) -> (CaptureKind, ClipDescriptor<'static>) {
[m         // Helper is unused directly; tests build descriptors inline to
         // keep lifetimes explicit.
         unreachable!()
Diff in /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15/src/native/capture_language/clip_placement.rs:492:
         };
         let refusal = resolve_clip(&descriptor).expect_err("must refuse");
         assert_eq!(refusal.code, "multi_note_marker");
[31m-        assert!(refusal.message.contains("cash"), "message: {}", refusal.message);
[m[31m-        assert!(!refusal.message.contains("@foo+bar"), "message: {}", refusal.message);
[m[32m+        assert!(
[m[32m+            refusal.message.contains("cash"),
[m[32m+            "message: {}",
[m[32m+            refusal.message
[m[32m+        );
[m[32m+        assert!(
[m[32m+            !refusal.message.contains("@foo+bar"),
[m[32m+            "message: {}",
[m[32m+            refusal.message
[m[32m+        );
[m     }
 }
 
Diff in /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15/src/native/capture_language/editor_parse.rs:4264:
     // planner backstop, and the shared resolver owns the copy.
     if parsed.mode == EditorMode::SubBullet
         && parsed.body.trim().is_empty()
[31m-        && parsed.sub_bullets.iter().any(|bullet| bullet.depth.is_first())
[m[32m+        && parsed
[m[32m+            .sub_bullets
[m[32m+            .iter()
[m[32m+            .any(|bullet| bullet.depth.is_first())
[m     {
         let message = super::clip_placement::multi_note_clip_message(
             parsed.route.as_deref(),
Diff in /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15/src/native/capture_language/editor_parse.rs:4271:
             &parsed.body,
         );
         let range = parsed.spans.iter().find_map(|span| {
[31m-            (span.kind == SpanKind::Directive)
[m[31m-                .then_some((span.start, span.end))
[m[32m+            (span.kind == SpanKind::Directive).then_some((span.start, span.end))
[m         });
         parsed.diagnostics.push(Diagnostic {
             severity: Severity::Error,
Diff in /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15/src/native/capture_language/editor_parse.rs:7528:
             .iter()
             .any(|diagnostic| diagnostic.code == "multi_note_marker")
     {
[31m-        let schedule_span = spans.iter().find(|span| {
[m[31m-            matches!(span.kind, SpanKind::Schedule)
[m[31m-        });
[m[31m-        let priority_span = spans.iter().find(|span| {
[m[31m-            matches!(span.kind, SpanKind::Priority)
[m[31m-        });
[m[32m+        let schedule_span = spans
[m[32m+            .iter()
[m[32m+            .find(|span| matches!(span.kind, SpanKind::Schedule));
[m[32m+        let priority_span = spans
[m[32m+            .iter()
[m[32m+            .find(|span| matches!(span.kind, SpanKind::Priority));
[m         let refusal = if seen.schedule {
             let offset = schedule_span
                 .and_then(|span| item.source.get(span.start..span.end))
Diff in /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15/src/native/capture_language/item.rs:880:
     };
 
     apply_directives(&mut outcome.parsed, &directive_occurrences)?;
[31m-    let parent_raw = item
[m[31m-        .lines
[m[31m-        .first()
[m[31m-        .map(|line| line.raw.text)
[m[31m-        .unwrap_or("");
[m[32m+    let parent_raw = item.lines.first().map(|line| line.raw.text).unwrap_or("");
[m     refuse_clip_on_incompatible_kind(&outcome.parsed, parent_raw, template)?;
 
     if super::type_marker::is_existing_task_action(&outcome.parsed)
Diff in /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15/src/native/capture_language/item.rs:2169:
     };
     match super::clip_placement::resolve_clip(&descriptor) {
         Ok(_) => Ok(()),
[31m-        Err(refusal) => Err(CaptureItemParseError::coded(
[m[31m-            refusal.code,
[m[31m-            refusal.message,
[m[31m-        )),
[m[32m+        Err(refusal) => {
[m[32m+            Err(CaptureItemParseError::coded(refusal.code, refusal.message))
[m[32m+        }
[m     }
 }
 
Diff in /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15/src/native/capture_language/mod.rs:108:
 pub(crate) use self::bare_name::glued_named_start;
 pub(crate) use self::bare_name::named_start_token;
 pub(crate) use self::bare_name::trailing_glued_timing;
[32m+pub(crate) use self::clip_placement::multi_note_clip_message;
[m pub(crate) use self::close_log::assign_log_positions;
 pub(crate) use self::close_log::lexical_worked_tasks_with_all;
 pub(crate) use self::close_log::PositionalLogError;
Diff in /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15/src/native/capture_language/mod.rs:155:
 pub(crate) use self::drawer_bullet::authored_level_groups;
 pub(crate) use self::drawer_bullet::empty_drawer_bullet_error;
 pub(crate) use self::drawer_bullet::first_level_groups as drawer_bullet_groups;
[31m-pub(crate) use self::clip_placement::multi_note_clip_message;
[m pub(crate) use self::drawer_bullet::multi_note_clip_error;
 pub(crate) use self::drawer_bullet::multi_note_marker_error_for;
 pub(crate) use self::drawer_bullet::multi_note_priority_error;
Diff in /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15/tests/cli/capture/clip_surfaces/misplaced.rs:9:
 fn child_note_clip_files_under_the_parent_today() {
     // A child-line `%c` under a new task lands under the parent today;
     // grammar 41 nests it under the child note instead.
[31m-    assert_four_surfaces(
[m[31m-        "misplaced-child",
[m[31m-        "Fix thing\n- child note %c",
[m[31m-        true,
[m[31m-

… and 18349 more characters

## Attachments

- 🔒 c\_directive\_warnings\_i\_think.txt · text/plain · 3.05469 KiB (private attachment)

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-sr.1](bob-cli-sr.1.md) | One clip placement resolver behind every surface | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [bob-cli-sr.10](bob-cli-sr.10.md) | Clips in record notes | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [bob-cli-sr.11](bob-cli-sr.11.md) | The clip you previewed is the clip you capture | ✓ closed | small | 2026-12-01 | 1 | 1 |
| [bob-cli-sr.12](bob-cli-sr.12.md) | Every clip names its destination | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [bob-cli-sr.13](bob-cli-sr.13.md) | Bob Mac Capture clip targets, grouped cards, and clip\_changed | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [bob-cli-sr.14](bob-cli-sr.14.md) | Record the line-owned clip rule in memory | ✓ closed | small | 2026-12-01 | 1 | 1 |
| [bob-cli-sr.2](bob-cli-sr.2.md) | Fix the live %c data-loss and notebook defects | ✓ closed | small | 2026-12-01 | 1 | 1 |
| [bob-cli-sr.3](bob-cli-sr.3.md) | Exact preview rows on the capture JSON wire | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [bob-cli-sr.4](bob-cli-sr.4.md) | Bob Mac Capture renders Bob's preview rows and refusals once | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [bob-cli-sr.5](bob-cli-sr.5.md) | Grammar 41: %c becomes line-owned | ✓ closed | large | 2026-12-01 | 1 | 0 |
| [bob-cli-sr.6](bob-cli-sr.6.md) | Clips on existing tasks, links, and fan-out | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [bob-cli-sr.7](bob-cli-sr.7.md) | Clips throughout notebooks | ✓ closed | medium | 2026-12-01 | 1 | 2 |
| [bob-cli-sr.8](bob-cli-sr.8.md) | Clips in project-note rows, section lists, and Pomodoro notes | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [bob-cli-sr.9](bob-cli-sr.9.md) | Clips in Pomodoro-close and past Work Logs | ✓ closed | medium | 2026-12-01 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sr: Line-owned %c: the clipboard lands where you type it [closed]"]
    n1["bob-cli-sr.1: One clip placement resolver behind every surface [closed]"]
    n2["bob-cli-sr.10: Clips in record notes [closed]"]
    n3["bob-cli-sr.11: The clip you previewed is the clip you capture [closed]"]
    n4["bob-cli-sr.12: Every clip names its destination [closed]"]
    n5["bob-cli-sr.13: Bob Mac Capture clip targets, grouped cards, and clip_changed [closed]"]
    n6["bob-cli-sr.14: Record the line-owned clip rule in memory [closed]"]
    n7["bob-cli-sr.2: Fix the live %c data-loss and notebook defects [closed]"]
    n8["bob-cli-sr.3: Exact preview rows on the capture JSON wire [closed]"]
    n9["bob-cli-sr.4: Bob Mac Capture renders Bob's preview rows and refusals once [closed]"]
    n10["bob-cli-sr.5: Grammar 41: %c becomes line-owned [closed]"]
    n11["bob-cli-sr.5.1: Complete line-owned clipboard capture in grammar 41 [closed]"]
    n12["bob-cli-sr.5.1.1: Prepare plural clip storage and atomic persistence [closed]"]
    n13["bob-cli-sr.5.1.2: Prepare line-owned parsing behind the grammar-40 adapter [closed]"]
    n14["bob-cli-sr.5.1.3: Place clip sites in task and ordinary note blocks [closed]"]
    n15["bob-cli-sr.5.1.4: Finish existing notebook and fan-out paths and per-site output [closed]"]
    n16["bob-cli-sr.5.1.5: Activate grammar 41 and verify the complete public contract [closed]"]
    n17["bob-cli-sr.6: Clips on existing tasks, links, and fan-out [closed]"]
    n18["bob-cli-sr.7: Clips throughout notebooks [closed]"]
    n19["bob-cli-sr.8: Clips in project-note rows, section lists, and Pomodoro notes [closed]"]
    n20["bob-cli-sr.9: Clips in Pomodoro-close and past Work Logs [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n10 --> n11
    n11 --> n12
    n11 --> n13
    n11 --> n14
    n11 --> n15
    n11 --> n16
    n0 --> n17
    n0 --> n18
    n0 --> n19
    n0 --> n20
    n1 -.-> n8
    n1 -.-> n10
    n2 -.-> n4
    n3 -.-> n5
    n4 -.-> n5
    n7 -.-> n10
    n8 -.-> n9
    n8 -.-> n10
    n9 -.-> n5
    n10 -.-> n2
    n10 -.-> n3
    n10 -.-> n17
    n10 -.-> n18
    n10 -.-> n19
    n10 -.-> n20
    n12 -.-> n13
    n13 -.-> n14
    n14 -.-> n15
    n15 -.-> n16
    n17 -.-> n4
    n17 -.-> n6
    n18 -.-> n4
    n19 -.-> n4
    n19 -.-> n6
    n20 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sr.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.1/README.md) | [bob-cli-sr.1](bob-cli-sr.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-sr.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.10/README.md) | [bob-cli-sr.10](bob-cli-sr.10.md) | 1 |
| [bbugyi200.apollo.bob-cli-sr.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.11/README.md) | [bob-cli-sr.11](bob-cli-sr.11.md) | 1 |
| [bbugyi200.apollo.bob-cli-sr.12](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.12/README.md) | [bob-cli-sr.12](bob-cli-sr.12.md) | 1 |
| [bbugyi200.apollo.bob-cli-sr.13](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.13/README.md) | [bob-cli-sr.13](bob-cli-sr.13.md) | 1 |
| [bbugyi200.apollo.bob-cli-sr.14](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.14/README.md) | [bob-cli-sr.14](bob-cli-sr.14.md) | 1 |
| [bbugyi200.apollo.bob-cli-sr.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.2/README.md) | [bob-cli-sr.2](bob-cli-sr.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-sr.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.3/README.md) | [bob-cli-sr.3](bob-cli-sr.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-sr.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sr.4.md) | [bob-cli-sr.4](bob-cli-sr.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-sr.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sr.5.md) | [bob-cli-sr.5](bob-cli-sr.5.md) | 0 |
| [bbugyi200.apollo.bob-cli-sr.5.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.5.1.1/README.md) | [bob-cli-sr.5.1.1](bob-cli-sr.5.1.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-sr.5.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.5.1.2/README.md) | [bob-cli-sr.5.1.2](bob-cli-sr.5.1.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-sr.5.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.5.1.3/README.md) | [bob-cli-sr.5.1.3](bob-cli-sr.5.1.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-sr.5.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.5.1.4/README.md) | [bob-cli-sr.5.1.4](bob-cli-sr.5.1.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-sr.5.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.5.1.5/README.md) | [bob-cli-sr.5.1.5](bob-cli-sr.5.1.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-sr.5.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sr.5.1.land.md) | [bob-cli-sr.5.1](bob-cli-sr.5.1.md) | 3 |
| [bbugyi200.apollo.bob-cli-sr.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.6/README.md) | [bob-cli-sr.6](bob-cli-sr.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-sr.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.7/README.md) | [bob-cli-sr.7](bob-cli-sr.7.md) | 2 |
| [bbugyi200.apollo.bob-cli-sr.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.8/README.md) | [bob-cli-sr.8](bob-cli-sr.8.md) | 1 |
| [bbugyi200.apollo.bob-cli-sr.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.9/README.md) | [bob-cli-sr.9](bob-cli-sr.9.md) | 1 |
| [bbugyi200.apollo.bob-cli-sr.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sr.land.md) | [bob-cli-sr](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c72086c`](https://github.com/bobs-org/bob-cli/commit/c72086cbce061abf2a9089a5e2a685f473be38df) | fix(capture): nest same-line req clips and repair notebook clip wrappers | [bob-cli-sr.2](bob-cli-sr.2.md) | 2026-12-01 12:47:57 EST |
| bob-cli | [`a1668b1`](https://github.com/bobs-org/bob-cli/commit/a1668b17c02b1a48caaea64ed712c1c8cd119c9b) | feat(capture): one clip placement resolver behind every surface | [bob-cli-sr.1](bob-cli-sr.1.md) | 2026-12-01 12:59:49 EST |
| bob-cli | [`ee2dd35`](https://github.com/bobs-org/bob-cli/commit/ee2dd35e8cf18fbf2819444baef54b6992228c82) | feat(capture): add exact preview rows to capture JSON | [bob-cli-sr.3](bob-cli-sr.3.md) | 2026-12-01 14:20:34 EST |
| bob-cli | [`729ae77`](https://github.com/bobs-org/bob-cli/commit/729ae779e158b1c0faea96efd8b9403ec422acd4) | feat(capture): support plural clip plans with shared save and rollback | [bob-cli-sr.5.1.1](bob-cli-sr.5.1.1.md) | 2026-12-01 15:25:32 EST |
| bob-mac-capture | [`bob-mac-capture@5315550`](https://github.com/bobs-org/bob-mac-capture/commit/53155504cd0882fe6411fadba06bdc131efb3d52) | feat(mac-capture): render preview rows and coded refusals once | [bob-cli-sr.4](bob-cli-sr.4.md) | 2026-12-01 15:41:20 EST |
| bob-cli | [`cb610dd`](https://github.com/bobs-org/bob-cli/commit/cb610dd733901afd0b4029a032a8e6bd0c5e173d) | feat(capture): collect line-owned clip source anchors behind a grammar-40 adapter | [bob-cli-sr.5.1.2](bob-cli-sr.5.1.2.md) | 2026-12-01 17:24:49 EST |
| bob-cli | [`c02481d`](https://github.com/bobs-org/bob-cli/commit/c02481d9f4101fed1881e294bf1870f578ff940e) | feat(capture): place line-owned clip sites in task and note blocks | [bob-cli-sr.5.1.3](bob-cli-sr.5.1.3.md) | 2026-12-01 19:01:35 EST |
| bob-cli | [`716b617`](https://github.com/bobs-org/bob-cli/commit/716b617a8894c2324ebb0c3b3f112b61858cc727) | feat(capture): adapt remaining clip writers to shared site machinery | [bob-cli-sr.5.1.4](bob-cli-sr.5.1.4.md) | 2026-12-01 20:33:28 EST |
| bob-cli | [`52db8a3`](https://github.com/bobs-org/bob-cli/commit/52db8a37207ca1d9009cd3c49d8be01e6b29b40f) | feat(capture)!: activate line-owned clipboard capture in grammar 41 | [bob-cli-sr.5.1.5](bob-cli-sr.5.1.5.md) | 2026-12-02 00:49:04 EST |
| bob-cli | [`aa8c801`](https://github.com/bobs-org/bob-cli/commit/aa8c801a5e8692cbf6168501c53b982ad5b00a91) | fix(capture): stop notebook child-line %c duplicating onto the parent | [bob-cli-sr.5.1](bob-cli-sr.5.1.md) | 2026-12-02 02:30:27 EST |
| bob-cli | [`c9a7d72`](https://github.com/bobs-org/bob-cli/commit/c9a7d72cec3e10302476debf6db04ac11c1d275d) | docs(capture): finish grammar-41 clip help and docs | [bob-cli-sr.5.1](bob-cli-sr.5.1.md) | 2026-12-02 02:31:33 EST |
| bob-cli--plans | [`bob-cli--plans@4d31557`](https://github.com/bobs-org/bob-cli--plans/commit/4d31557a0e48fa11a05cc8b9e7a68d4469c52ef1) | chore: mark capture\_clip\_grammar\_41 plan done | [bob-cli-sr.5.1](bob-cli-sr.5.1.md) | 2026-12-02 02:33:55 EST |
| bob-cli | [`a218a17`](https://github.com/bobs-org/bob-cli/commit/a218a17710f44e4de1ee033f091e81f144e55fcd) | feat(capture): guard clipboard captures against stale previews | [bob-cli-sr.11](bob-cli-sr.11.md) | 2026-12-02 02:56:21 EST |
| bob-cli | [`8bfc5d2`](https://github.com/bobs-org/bob-cli/commit/8bfc5d2106fdc3e0df6fe6ab00c3af39b526b83a) | feat(capture): support clips in record notes | [bob-cli-sr.10](bob-cli-sr.10.md) | 2026-12-02 03:46:41 EST |
| bob-cli | [`cdb50ff`](https://github.com/bobs-org/bob-cli/commit/cdb50ff82854de68b37e6831390d7aa9b5d307b5) | feat(capture): nest %c under Pomodoro-close Work Log entries | [bob-cli-sr.9](bob-cli-sr.9.md) | 2026-12-02 04:36:51 EST |
| bob-cli | [`6683569`](https://github.com/bobs-org/bob-cli/commit/6683569938701fab3f2c6bba76a1562dc05ef9dd) | feat(capture): land line-owned %c clips throughout notebooks | [bob-cli-sr.7](bob-cli-sr.7.md) | 2026-12-02 05:11:58 EST |
| bob-cli | [`78fea3f`](https://github.com/bobs-org/bob-cli/commit/78fea3fa9ac2613977bce9b70892b2dd1881068b) | fix(capture): register clip digest flag and keep record %c | [bob-cli-sr.7](bob-cli-sr.7.md) | 2026-12-02 05:14:24 EST |
| bob-cli | [`ce09c9c`](https://github.com/bobs-org/bob-cli/commit/ce09c9c84d3340dbdcbf4b7ec8c66561f1613cad) | feat(capture): place line-owned clips on project-note task surfaces | [bob-cli-sr.8](bob-cli-sr.8.md) | 2026-12-02 05:58:14 EST |
| bob-cli | [`4cf5577`](https://github.com/bobs-org/bob-cli/commit/4cf55774216110fcf72de3b06d96a1cede7da25f) | feat(capture): place line-owned %c on existing tasks, links, and fan-out | [bob-cli-sr.6](bob-cli-sr.6.md) | 2026-12-02 09:09:59 EST |
| bob-cli | [`7959344`](https://github.com/bobs-org/bob-cli/commit/7959344f09197d549454005f3a304a0337fef2d0) | docs(memory): record the line-owned %c clip decision | [bob-cli-sr.14](bob-cli-sr.14.md) | 2026-12-02 10:02:42 EST |
| bob-cli | [`c45aaa5`](https://github.com/bobs-org/bob-cli/commit/c45aaa5fe34de84b31478c3730e01fe123da1b63) | feat(capture): name every clip's destination and stamp clip provenance on block rows | [bob-cli-sr.12](bob-cli-sr.12.md) | 2026-12-02 12:44:38 EST |
| bob-mac-capture | [`bob-mac-capture@4fedae8`](https://github.com/bobs-org/bob-mac-capture/commit/4fedae8c4d5a6e27ba73e1b2d1c305ccca224fe3) | feat(capture): name clip targets, group clip sites, and guard stale clipboards | [bob-cli-sr.13](bob-cli-sr.13.md) | 2026-12-02 15:03:15 EST |
| bob-cli | [`07aef50`](https://github.com/bobs-org/bob-cli/commit/07aef50cf7b6a43fd446e90111f8cb04ae4ca233) | fix(capture): land line-owned %c with shared destinations and clip rows | [bob-cli-sr](README.md) | 2026-12-02 17:34:32 EST |
| bob-mac-capture | [`bob-mac-capture@d9f1a04`](https://github.com/bobs-org/bob-mac-capture/commit/d9f1a04ae88d6211deee0419f147ae963604fe94) | docs(capture): trim capture-previews page under 6000-word budget | [bob-cli-sr](README.md) | 2026-12-02 17:35:52 EST |
| bob-cli--plans | [`bob-cli--plans@9aa1f03`](https://github.com/bobs-org/bob-cli--plans/commit/9aa1f03b9a89820d8914cd139a14245491c428b7) | docs(plans): mark capture\_clip\_line\_owned epic done | [bob-cli-sr](README.md) | 2026-12-02 17:36:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sr.1][1] | check epic scope | 1 |
| read-by | [agent:bob-cli-sr.12][2] | check epic notes for phase guidance | 1 |
| read-by | [agent:bob-cli-sr.13][3] | Need epic children status for mac-clip-destinations | 1 |
| read-by | [agent:bob-cli-sr.8][4] | Need epic scope for phase 8 | 1 |
| read-by | [agent:bob-cli-sr.9][5] | Need parent epic scope, sibling phases, and whether earlier clip-worklogs work is recorded | 1 |
| read-by | [agent:h7][6] | Context for writing a %c capture-panel user guide | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.12/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.13/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.8/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.9/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.h7/README.md

<!-- sase:referenced-by:end -->
