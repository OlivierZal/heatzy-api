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
- A suite that moves the clock stubs `Temporal.Now`, never `Date`, through
  the spies of `@olivierzal/api-core/testing`.
