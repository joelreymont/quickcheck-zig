---
title: Implement enum shrinking by declaration order
status: closed
priority: 2
issue-type: task
created-at: "\"2026-01-08T14:36:33.708763+02:00\""
closed-at: "2026-01-08T15:20:34.579518+02:00"
close-reason: completed
---

File: src/zcheck.zig:288-296. Limitation: enums are not shrunk. Proposed fix: add shrinkEnum() that, for tagged enums, steps toward the first declared value (or smaller tag value) while preserving a stable order; add tests to validate shrinking picks earlier variants.
