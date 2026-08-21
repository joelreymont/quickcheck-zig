---
title: Add structured failure reporting API
status: closed
priority: 2
issue-type: task
created-at: "\"2026-01-08T14:37:10.327127+02:00\""
closed-at: "2026-01-08T15:20:34.592217+02:00"
close-reason: completed
---

File: src/zcheck.zig:91-127. Limitation: check() prints to stderr and returns error.PropertyFailed without failure data, so callers cannot capture the counterexample programmatically. Proposed fix: add a new API (e.g., checkWithResult or checkDetailed) that returns a typed struct { seed, iteration, original, shrunk } for Args; make printing optional via Config.
