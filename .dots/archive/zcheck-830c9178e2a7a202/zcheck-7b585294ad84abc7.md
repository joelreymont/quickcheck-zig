---
title: Implement union shrinker
status: closed
priority: 2
issue-type: task
created-at: "\"2026-01-08T14:36:06.846749+02:00\""
closed-at: "2026-01-08T15:20:34.429967+02:00"
close-reason: completed
---

File: src/zcheck.zig:288-296. Add shrinkUnion() and a union case in shrinkOnce(); for tagged unions, use std.meta.activeTag to find active field, try shrinking the active payload, and optionally try switching to earlier tags as a secondary shrink strategy.
