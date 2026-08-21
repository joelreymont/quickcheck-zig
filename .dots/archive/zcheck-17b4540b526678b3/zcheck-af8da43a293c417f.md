---
title: Define generic BoundedSlice type
status: closed
priority: 2
issue-type: task
created-at: "\"2026-01-08T14:36:20.628118+02:00\""
closed-at: "2026-01-08T15:20:34.464594+02:00"
close-reason: completed
---

File: src/zcheck.zig:25-78. Add a comptime factory (e.g., pub fn BoundedSlice(comptime T: type, comptime max_len: usize) type) returning a struct with buf: [max_len]T and len, plus slice() and fromSlice() helpers.
