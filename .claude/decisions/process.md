# Process and releases: the record

The dated record behind the "Always" and "Process" sections of `CLAUDE.md`,
and behind the `release` skill.

## The package

Typed Node.js client for the Heatzy (Gizwits) API. ESM only,
Node >= 22.20 (`engines`, the device floor the code needs where it
runs; `.nvmrc` names the INSTALL floor, 22.23.0 — the lowest Node the
dev tree installs on, derived in `@olivierzal/configs` from the tree
(es-x `^22.23.0` since configs 7.0.0) and re-derived there, never
nudged here), published to GitHub Packages.
`erasableSyntaxOnly` is on:
no runtime enums, no parameter properties, no runtime namespaces.
Architecture, toolchain and process are aligned on the sibling
`melcloud-api` repo — when in doubt, mirror it.

`.nvmrc` stopped naming a floor on 2026-12-31: it is the Node to develop
on, 26, decided in configs, whose record on dependencies has the reasons
and the measures. `engines` did not move, and `dist` comes out the same to
the byte on 22.24.0 and on 26.15.1.

## Repo process

- Companion docs are part of a change's definition of done: whenever a
  PR changes behavior, API surface, requirements or process, the same
  PR updates the affected companion files (README.md, CONTRIBUTING.md,
  SECURITY.md, CLAUDE.md) — never a later sweep; the 2026-08 README
  audit caught exactly the drift this prevents (a shipped Home ATW
  driver absent from its README, a stale `Result` kind list).
- The README speaks to the package's USER: what it gives, how to install
  it and how to use it, with examples that compile. It never explains
  how the package is built or why (owner's rule, 2026-11-22): the
  architecture and the full surface are the generated reference's, the
  doctrine and its reasons are `CLAUDE.md`'s and `.claude/`'s, the
  workflow is CONTRIBUTING.md's. Nothing compiles or lints its examples (the lint
  reads the Markdown, not the fences, and prettier only formats them),
  so each one is checked by hand against `src/index.ts` and the
  signatures it calls. It is also the index page of the generated
  reference (typedoc's `readme`), which is why its License and Node
  badges link to absolute GitHub URLs: a relative badge target is dead
  on that site. Much of what it states is rendered NOWHERE else, so it
  follows the code by hand: above all which attribute each product
  accepts as a write (the `//` comments of `PostAttributes`, which
  typedoc does not render), the Glow setpoint bounds
  (`GLOW_SETPOINT_RANGES`, which is not exported) and the run-time
  figures, the request timeout apart (the last paragraph of
  `core-boundary.md` says where each one lives).

- The PR title IS the commit that lands: `squash_merge_commit_title` is
  `PR_TITLE`, so the title is the single source (under the former
  `COMMIT_OR_PR_TITLE`, a one-commit PR silently took its commit subject
  instead). It must follow Conventional Commits, which the required
  `PR title` check enforces (`.github/workflows/pr-title.yml`,
  byte-identical in the SEVEN repos that call the family reusables —
  every repo but `configs`, which hosts them and whose own copy
  differs; md5-verified 2026-08-30, the count having gone stale at five
  when `api-core` joined) — default type set, no scope
  allowlist, and no `subjectPattern`: subjects legitimately open on a
  proper noun. Dependabot's prefixes are pinned to `build(deps)` /
  `build(deps-dev)` rather than inferred, which is what had this repo
  land bare `Bump …` titles with no type at all.
  The **subject** casing stays inferred and cannot be pinned:
  `commit-message` accepts only `prefix`, `prefix-development` and
  `include`, so Dependabot keeps matching each repo's own history
  (`Bump undici` in one, `bump temporal-polyfill` in another). Left
  alone by decision (2026-08): a Dependabot commit subject is not a
  contract, the PR title is — and the `PR title` check already holds
  that one.
- After every push, monitor the triggered pipelines to completion — the
  PR checks after a push, the publish run after a release — and act on
  the outcome: rerun transient infra failures (a SonarCloud 504 is not
  a finding), fix real ones. Work is not done while its pipeline is red
  or unwatched.
- Every review thread (Copilot or human) must end RESOLVED: with a code
  change when the point holds, or with a reasoned reply when it does
  not — verify claims against sources before acting either way.
- Auto-merge is never armed on an authored PR (verdict 2026-09-07:
  api-core#12 had it armed and merged 13 s before Copilot's review
  landed, leaving two threads on a merged PR, one of them real). A PR is
  merged by hand, on its FINAL head, once three things hold at once:
  every check is SUCCESS or SKIPPED, the Sonar PR window is at zero open
  issues with the gate OK, and every review thread is settled. The
  Dependabot lane (`.github/workflows/dependabot.yml` arming
  `gh pr merge --auto` once CI passes) is the one deliberate exception
  and stays as documented.
- SonarCloud must be spotless for a PR to merge — and the quality gate
  passing is necessary, NOT sufficient: the free-tier gate tolerates
  3 % duplication on new code, lets code smells through, and cannot be
  customized, so the real bar is ours, held in review. That bar is
  zero on BOTH windows — new code and overall alike: zero open issues
  of every kind (bugs, code smells, vulnerabilities) across the whole
  project, 0 % duplicated lines across the whole codebase, and 100 %
  coverage (within the exclusions `sonar-project.properties`
  declares). A Sonar finding is handled like a lint error — the code
  adapts, or the divergence is settled as a documented verdict — never
  merged over.

## Releasing

- Publishing is not done until the consumer adopts: com.heatzy pins this
  library EXACTLY (no caret — a `^` is what silently held a published
  auth fix back for six days, 2026-08). Every release therefore ends
  with an adoption PR in com.heatzy bumping the exact pin; nothing reaches
  users otherwise.
- `SECURITY.md` names no version numbers by design ("only the latest
  published release") — nothing to bump there on release, and nothing
  that can drift.

- Publishing is release-triggered (`publish.yml`, a stub over configs'
  `reusable-publish.yml`): a **published GitHub
  Release** packs the tarball and publishes it to GitHub Packages. A
  release marked **prerelease** publishes under the `next` dist-tag; a
  normal one under `latest`. The version comes from `package.json` at
  the released commit, so bump it before tagging.
- Downstream `com.heatzy` (sibling repo) upgrades by pinning the dep to
  the new version, then running its `typecheck`/`lint`/`test`/`build`;
  open the PR from that repo. A major bump's breaking surface is the
  CHANGELOG section for that version.
