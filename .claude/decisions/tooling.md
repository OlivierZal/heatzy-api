# Tooling and workflows: the record

The dated record behind `.claude/rules/tooling.md`. A rule says what holds
now; an entry here says what was measured, and what was refused, on its
day. When the two disagree, the rule is right and this file is history.

## The Node to develop on

`.nvmrc` holds `26` since 2026-12-31, by a decision made in configs, whose
record on dependencies has the reasons and the measures. Until then it
named the install floor, 22.23.0. `engines` did not move, and `dist` comes out
the same to the byte on 22.24.0 and on 26.15.1.

## Commands

- `npm run lint` / `npm run lint:fix` — ESLint (runs with an 8 GB heap).
- `npm test` / `npm run test:coverage` — vitest; coverage must stay at 100%.
- `npm run typecheck` — the native 7.x compiler (`@typescript/native`,
  `npm:typescript@^7`), reached by its explicit path
  `node ./node_modules/@typescript/native/bin/tsc`; does not cover
  `*.config.ts` (the lint does). Keep that path in every script. Not
  because a bare `tsc` runs the wrong compiler today: re-measured
  2026-11-22, in this tree and in fresh installs under npm 10.9.8 and
  11.20.0, `.bin/tsc` is the native 7.x compiler and `tsc6` the only
  shim of the TypeScript 6 compat package (it was the other way round
  when the layout was adopted, in August 2026). Two installed packages
  declare a `tsc` bin, `@typescript/native` and `@typescript/old` (the
  TypeScript 6 the compat package depends on), and npm gives the shim to
  one of them: the explicit path names the package the script means, so
  a layout change fails loudly instead of swapping the compiler behind
  the shim. The TypeScript 6 line exists only for the tools that import
  the JS API (typedoc, typescript-eslint), which resolve
  `@typescript/typescript6` aliased under the `typescript` name — the
  official side-by-side layout.
- `npm run build` — purges `dist` before emitting, because `tsc` overwrites
  but never deletes: a module renamed or removed in `src` would otherwise
  survive in `dist`, and `files` ships that directory, so `prepare` would
  pack the fossil. The purge is inline rather than a `prebuild` hook so it
  cannot be skipped with `--ignore-scripts`.
- `npm run format` / `npm run format:fix` — prettier.
- `npm run docs` — typedoc. The config is `typedoc.config.js` (JSDoc-typed
  with `@ts-check`: typedoc cannot load `.ts` configs and silently ignores
  them); validation warnings fail the build. `typedoc` and the two
  plugins the shared preset names (`typedoc-plugin-mdn-links`,
  `typedoc-plugin-coverage`) are THIS repo's devDependency pins —
  declared here since the 10.0.0 rewrite, bumped by Dependabot: since
  configs 5.0.0 none of the three appears in any field `npm install`
  reads on the configs side — GitHub Packages strips
  `peerDependenciesMeta` from the packument, so the optional peer 4.x
  declared landed as a mandatory one in the three apps' locks — and the
  preset only names the plugins for typedoc to load from this tree. The
  core is NOT external to this reference (`externalPattern` leaves
  `@olivierzal` out): the theme hides an external package's members
  until its reader ticks "External", and under the default pattern that
  hid, on a first visit, eleven of the twenty-two members of `HeatzyAPI`
  (`authenticate`, `logOut`, `dispose`, `setSyncInterval`…), measured
  2026-11-23. What stays hidden is `Error`'s own and Temporal's.
  `LifecycleEvents` is an alias of the core's generic, which typedoc
  renders as a name and no more: TypeDoc's `@interface` tag makes it
  render the seven callbacks. `jsdoc/check-tag-names` reads that tag as
  JSDoc's (redundant in TypeScript) and has no exemption for it, hence
  the described disable around that one block.

## Tooling boundary (@olivierzal/configs)

The shared tooling lives in `@olivierzal/configs` (exact pin): the
eslint `library` preset (plugins are the package's dependencies — no
plugin devDeps here), the prettier config (`"prettier"` key in
package.json, no local file), the `tsconfig/library` base, `typedocBase`
and the vitest fragments — `swcPlugin`, and since configs 4.5.0 the
`coverageDefaults` bar (`text` + `lcov` reporters, 100 % on all four
axes) spread into `test.coverage`. The overlays keep ONLY per-repo
verdicts: the lint ignores (`scripts/`), the Gizwits `wireNamingEntries`
splice, tsconfig `outDir`/`include`, the coverage `include` glob (which
files count is identity; how high the bar sits is not), and the typedoc
identity (name, links, `intentionallyNotExported`). Do not re-declare
family policy locally —
a rule evaluation or version bump happens in configs, adoption is a
reviewed pin bump. `tsconfig.json` and `tsconfig.build.json` both
extend `tsconfig/library` directly and keep the path-bearing keys local
(`outDir`, `include`; the build config narrows `include` to `src` and
sets `rootDir`) — configs 5.0.0 ships the two plain bases and nothing
else, the content-free `-build` aliases it used to export having never
been extended here. All ten workflows are stubs calling the family
reusables in OlivierZal/configs, pinned `@<sha> # vX.Y.Z` — since
configs 5.0.0 `publish.yml` and `docs.yml` too (`reusable-publish.yml`,
`reusable-docs.yml`): the caller keeps the `release` trigger and grants
exactly what the called jobs declare (the `npm` and `github-pages`
environments travel with them), and the composite
`setup-node-and-install` action is gone since the configs 6.1.0
adoption — the called jobs reach configs' own copy through
`$/`, GitHub's self-repository syntax (the repository that defines the
workflow, at the running commit; GitHub.com only, runner 2.336.0 or
newer); the reusable hands each install the job `GITHUB_TOKEN` as
`npm-token` (the configs dependency lives on GitHub Packages, where
even reads need auth). `docs.yml` also takes a `workflow_dispatch` boolean
`dry-run`: the reusable builds and packs the site without deploying it
— the one rehearsal a release-only path gets, so dispatch it once after
every adoption that moves the configs ref and watch the build half
succeed before a release reaches the deploy half.

## The pipelines

- The SonarCloud project runs **CI-based analysis** (the `ci.yml` scan
  step on the `22` leg): **Automatic Analysis must stay DISABLED** in
  the project's Administration settings. If it is on, the CI scanner
  aborts with `exit 3` ("running CI analysis while Automatic Analysis is
  enabled") and fails the required `Test (Node 22)` leg — and
  autoscan miscategorized the `S2245` `Math.random` jitter as a
  _vulnerability_ (quality gate red) instead of the reviewable
  _hotspot_ the CI scanner raised, back when the retry backoff lived
  in this repo's `retry-backoff.ts`. That code is `@olivierzal/api-core`'s
  since the 16.1.0 extraction (its shim swept in 16.1.1), and the
  "retry timing is not security-sensitive" verdict is recorded there;
  the disable-autoscan rule outlives the example.
- Dependabot PRs auto-merge via `gh pr merge --auto`. GitHub merge
  queue is impossible here — the feature is gated on ORGANISATION
  ownership and this repo is user-owned (verified 2026-08 against the
  docs source) — so the workflows declare no `merge_group` trigger.
- The docs site deploys only on release or `gh workflow run docs.yml`
  (`-f dry-run=true` builds and packs it without deploying — the
  release-path rehearsal).
- CI: `Test (Node latest)` is `continue-on-error` by design — keep it
  out of required status checks. Sonar coverage runs on the `22` leg
  only.
