---
title: Handle comptime/default struct fields in generation
status: closed
priority: 2
issue-type: task
created-at: "\"2026-01-08T14:35:54.925892+02:00\""
closed-at: "2026-01-08T15:20:34.559970+02:00"
close-reason: completed
---

File: src/zcheck.zig:243-247. Root cause: generateStruct() assigns every field, which fails for comptime fields and ignores default_value fields that may encode invariants. Proposed fix: skip fields where field.is_comptime is true; if default_value is present and you want to preserve invariants, use it unless a config flag says to override; add tests with a struct containing comptime and default fields.
