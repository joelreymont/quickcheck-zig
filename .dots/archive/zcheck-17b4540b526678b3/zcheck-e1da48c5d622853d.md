---
title: Shrink bounded slice values
status: closed
priority: 2
issue-type: task
created-at: "\"2026-01-08T14:36:26.872578+02:00\""
closed-at: "2026-01-08T15:20:34.484052+02:00"
close-reason: completed
---

File: src/zcheck.zig:288-296 and shrink helpers. Add shrinkBoundedSlice() that first shrinks length (toward 0) then shrinks elements; integrate into shrinkOnce().
