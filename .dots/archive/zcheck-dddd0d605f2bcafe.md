---
title: Make unsupported pointer types fail at compile time
status: closed
priority: 2
issue-type: task
created-at: "\"2026-01-08T14:35:40.466222+02:00\""
closed-at: "2026-01-08T15:20:34.570295+02:00"
close-reason: completed
---

File: src/zcheck.zig:151-154. Root cause: generate() uses @panic for pointer/slice types, so unsupported types compile and then crash at runtime. Proposed fix: replace @panic with @compileError (or comptime assert) so slices/pointers are rejected at compile time; add a compile-fail test or documentation note for the error message.
