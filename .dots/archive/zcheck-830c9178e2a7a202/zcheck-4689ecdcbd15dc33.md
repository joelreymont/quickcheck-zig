---
title: Add union generator/shrinker tests
status: closed
priority: 2
issue-type: task
created-at: "\"2026-01-08T14:36:10.168685+02:00\""
closed-at: "2026-01-08T15:20:34.441556+02:00"
close-reason: completed
---

File: src/zcheck.zig (tests section near end). Add tests for tagged union generation distribution and shrinking of active payload; include a union with multiple payload types and ensure shrinking reduces the failing payload; add compile-fail coverage for untagged unions if supported by test harness.
