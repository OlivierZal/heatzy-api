# Lint, types and tests: the record

The dated record behind `.claude/rules/code-style.md`. A rule says what holds
now; an entry here says what was measured, and what was refused, on its
day. When the two disagree, the rule is right and this file is history.

## Lint doctrine

Same doctrine as melcloud-api — code adapts to the rules, never the
reverse; no new disables; config-level `'off'` entries are triage
verdicts, not suppressions; zero warnings. Since the SessionAPI
adoption (16.1.0) the repo carries ZERO inline disables: the
single-flight `.finally()` left with `#ensureSession`, and the
parse-boundary cast and fire-and-forget `.catch()` had already left
with their mechanisms in the 1.0.0 extraction. The overlay
(`eslint.config.ts`) carries NO config-level exception of its own —
only the `scripts/` ignore and the Gizwits `wireNamingEntries` splice.
The two `files`-scoped rule sets that apply here — the TC39 decorator
set for `src/decorators/**` and the `temporal-polyfill` import
exemption for `src/temporal.ts` — are family policy emitted by
configs' `library` preset, and the polyfill itself is
`@olivierzal/api-core`'s dependency: this repo declares none, and
`src/temporal.ts` merely forwards the core's `temporal` entry point.

- All-type exports hoist the keyword (`export type { A, B }`); mixed
  exports keep inline `type` specifiers, mirroring the
  inline-type-imports style. No shipped rule enforces the export side
  (`consistent-type-exports` tolerates inline specifiers once present;
  `import-x/consistent-type-specifier-style` covers imports only): the
  convention is maintained by hand, in review — a bespoke
  `no-restricted-syntax` selector for it was removed by decision
  (2026-07-28).

## TypeScript & docs conventions

- Tool ownership: prettier = formatting, perfectionist = all sorting,
  `@typescript-eslint/naming-convention` = naming, import-x = imports,
  jsdoc plugin = doc comments on `src/**`.
- TSDoc: documented functions need `@param name - Description.` for
  every parameter, `@returns` for non-void, `@template` per generic,
  `@throws` where relevant; no blank line between the description and
  the first tag. One-liner `/** … */` is fine for consts, types, and
  schemas.
- Tests import vitest APIs explicitly (no globals) and use `it` inside
  `describe`, `.each` for tables, `describe(fn)` function titles.
  Boolean names take a semantic prefix (`is`, `has`, `should`…);
  `device` is the one sanctioned exception (its `false` is a sentinel).
