---
name: release
description: Release @olivierzal/heatzy-api, then adopt the release in com.heatzy.
disable-model-invocation: true
---

# Release, then adopt

Publishing is not done until com.heatzy adopts: it pins this library
exactly, and nothing reaches a user before that.

## Release

1. Version by the contract. A changed public shape is a major even when
   com.heatzy already complies.
2. The pull request that carries the change also bumps `version`
   (`npm version X.Y.Z --no-git-tag-version`), moves the entries of
   `## [Unreleased]` in CHANGELOG.md under `## [X.Y.Z] - YYYY-MM-DD`, and
   ends its title with `(X.Y.Z)`.
3. Once it is merged, publish the GitHub release `vX.Y.Z` on that commit
   of `main`. `publish.yml` first waits for the CI of that commit. A
   release marked prerelease goes out under `next`, any other under
   `latest`.
4. Follow `publish.yml` and `docs.yml` to their end.
5. Prove it through the registry,
   `npm view @olivierzal/heatzy-api@X.Y.Z version`, before saying it is
   published.

SECURITY.md names no version, on purpose: nothing to move there.

## Adopt

1. In com.heatzy, move the exact pin, then run its whole suite. The
   breaking surface of a major is its CHANGELOG section.
2. Ask whether the fix concerns `melcloud-api` too, in its code.
