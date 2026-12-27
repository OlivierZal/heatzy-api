# CLAUDE.md

Typed client for the Heatzy cloud, which runs on Gizwits, published to
GitHub Packages as `@olivierzal/heatzy-api`. Its host is the Homey app
`com.heatzy`, which pins it exactly.

ESM only. The code runs on the Homey, Node 22.20 or later (`engines`).
`.nvmrc` names a newer Node, the one the tooling needs.
`erasableSyntaxOnly` is on: no enum, no parameter property, no namespace
that exists at run time.

## Commands

Run the full suite before any push. Read the exit codes: never judge a
check through `tail` or `grep`.

- `npm run typecheck`
- `npm run lint`, `npm run lint:fix`
- `npm run format`, `npm run format:fix`: Prettier, which ESLint does not
  cover.
- `npm run test:coverage`: 100 % on the four axes.
- `npm run docs`: typedoc, which fails on a warning.
- `npm run lint:package`: a build, then `publint --strict`.
- One suite: `npx vitest run tests/unit/facades.test.ts`.

The scripts name the compiler by its path,
`node ./node_modules/@typescript/native/bin/tsc`. Never shorten it to
`tsc`: two installed packages declare that bin, and the path says which
one is meant.

## Always

- The wire is Gizwits'. Quote its names verbatim, and state no fact about
  it without what it rests on: a dated measurement, a product's own
  declaration, or the vendor's documents in `references/`.
- `melcloud-api` is the twin of this library on another wire: when in
  doubt, mirror it. What differs on purpose is in
  `.claude/decisions/twin.md`. A fix to one asks the question of the other
  the same day, and the answer is read in its code, never assumed.
- A mechanism (session, retries, HTTP, redaction, timers) belongs to
  `@olivierzal/api-core`. It changes there, and arrives here as a release
  and a reviewed pin bump.
- A log line names a radiator by its type and id, never by the name its
  owner typed: diagnostic reports end up in public issues.
- Version by the contract, not by who uses it: a changed public shape is a
  major even when com.heatzy already complies.
- README.md speaks to the package's user: what it gives, how to install
  it, how to use it, with examples that compile. How it is built, and
  why, goes under `.claude/`; the workflow, in CONTRIBUTING.md. Nothing
  compiles those examples, and part of what the README states is written
  nowhere else, such as which attribute each product accepts: check it by
  hand against `src/index.ts`.
- CHANGELOG.md takes an entry for every change a host can see.

## Process

- `main` takes pull requests only, squashed. The title is the commit that
  lands, so it follows Conventional Commits.
- A change updates its companion docs in the same pull request: README.md,
  CONTRIBUTING.md, SECURITY.md and the doctrine files below.
- After a push, follow the pipelines to their end and act on the result:
  rerun an infrastructure failure, fix a real one.
- Every review thread, Copilot's or a person's, ends resolved: a code
  change when the point holds, a reasoned reply when it does not. Check a
  claim against its source before acting on it either way.
- Merge by hand, on the final head, once every check is green, Sonar
  shows no open issue and no duplicated line, on the new code and on the
  whole project alike, and every thread is settled. Never arm auto-merge
  on an authored pull request: only the Dependabot lane does.
- A rule about lint, tsconfig or the shared workflows changes in
  `@olivierzal/configs` and arrives here as a reviewed pin bump.

## Where the rest lives

`.claude/rules/` holds the rules of one area each. A file there loads by
itself when a file its `paths` name is read. Read it yourself before
planning or reviewing a change in its area.

- `session.md`: Gizwits' error codes, sign-in, what ends a session.
- `registry.md`: facades that outlive an entity, the sync cycle, its
  failure lines.
- `wire.md`: schemas, vocabularies, the products' declarations.
- `products.md`: what each generation can do, and how it is written to.
- `redaction.md`: secret keys and personal data.
- `core-boundary.md`: what is api-core's and what is ours.
- `code-style.md`: disables, exports, tests.
- `tooling.md`: Node floors, typedoc, the workflows, Sonar.

`.claude/decisions/` is the dated record behind them, under the same
names, with `twin.md` for what differs from melcloud-api and `process.md`
for this file. Nothing loads it: read the entry before questioning or
changing the rule it stands behind.

`.claude/skills/release` is the release and its adoption in com.heatzy.
Only a person starts it, with `/release`.

A change to a rule edits its line in `.claude/rules/` and adds its dated
entry to the record, in the same pull request. This file keeps what every
session needs, under 200 lines.
