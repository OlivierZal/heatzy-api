---
paths:
  - 'src/**/*.ts'
  - 'tests/**/*.ts'
  - '/eslint.config.ts'
---

# Lint, types and tests

The record is `.claude/decisions/code-style.md`.

- The code adapts to the rules. Add no disable, inline or through an
  option: refactor until the rule passes.
- Hoist the keyword when every export is a type (`export type { A, B }`),
  and keep it inline in a mixed export. No rule holds this.
- A boolean reads as a question (`is`, `has`, `should`). `device` is the
  one exception, its `false` being a sentinel.
- Under fake timers, route `Temporal.Now` as well, through
  `mockTemporalNowInstant` or `mockTemporalNowZoned` of
  `@olivierzal/api-core/testing`. A runtime that ships `Temporal` keeps
  reading the real clock otherwise: such a suite passes on Node 22 and
  fails on the latest one.
