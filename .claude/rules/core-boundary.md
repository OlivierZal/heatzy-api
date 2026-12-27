---
paths:
  - 'src/{errors,http,observability,resilience}/**'
  - 'src/api/{heatzy,types}.ts'
  - 'src/decorators/index.ts'
  - 'src/temporal.ts'
  - '/package.json'
  - 'tests/helpers.ts'
  - 'tests/unit/{decorators,errors,http-client,observability}.test.ts'
---

# The boundary with api-core

The record is `.claude/decisions/core-boundary.md`.

- What stays here: the hooks of `HeatzyAPI`, the Gizwits error codes, the
  wire types and schemas, the secret keys, the facades. Everything else is
  a mechanism of the core.
- The transport check binds this repository's `HttpClient`, never the
  core's: a bare core client knows none of our secret keys. `HeatzyAPI`
  hands the bound `redaction` engine to the core for the same reason.
- An error class extends the core's through the package's name, never
  through `src/errors/index.ts`: that is a cycle at load.
- A failure line goes through `logFailure`. Never spell a chain of causes
  here.
- The suites here pin what is ours: the keys, the wiring, and that a
  re-exported class is the core's own. They never re-test the core.
- Test doubles come from `@olivierzal/api-core/testing`, which needs
  `vitest` among our devDependencies.
- At each move of the core's pin, read again the figures the README gives:
  retries, delays, windows. They are the core's, but for the five-second
  refresh and the 30-second timeout, both in `src/api/heatzy.ts`.
