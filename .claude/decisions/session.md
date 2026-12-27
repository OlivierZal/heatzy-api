# Sign-in and session: the record

The dated record behind `.claude/rules/session.md`. A rule says what holds
now; an entry here says what was measured, and what was refused, on its
day. When the two disagree, the rule is right and this file is history.

- **Gizwits answers nearly every failure with HTTP 400 — read the
  body's `error_code`, never the status** (<https://api.gizwits.com/errors>;
  `GizwitsErrorCode` in `src/http/failure.ts`). Since 21.3.0 three verdicts
  hang on it. (1) The reactive re-auth: `authFailureStatuses` stays
  `[401, 400]`, narrowed by `isAuthFailure: isTokenFailure` (api-core
  2.4.0) to a 401 or a 400 naming the token — 9004 `token invalid!`, 9006
  `token expired!`. (2) The sign-in: `doAuthenticate` raises
  `AuthenticationError` only for a refusal naming the credentials — 9005
  `user does not exist!`, 9020 `username or password error!`, 9026 `user
invalid!`, or a 401 — and rethrows anything else verbatim, which the
  core retries a minute later; not the core's `toAuthFailure`, whose
  vocabulary is now the token one. (3) The login rides no session
  (`dispatch(…, { authenticated: false })`): Gizwits checks a user token
  BEFORE the credentials and refuses a login carrying a stale one with
  9004, however valid they are — measured 2026-11-07 with fabricated
  credentials (no token header: `400 / 9005`; a bogus one: `400 /
9004`). Field report the same day: a server hiccup's 400 cleared a
  session valid until January, the re-login met the same hiccup and was
  read as refused credentials, the pair was parked and the owner told to
  sign in again — a restart signed straight back in. Until 21.3.0 every
  400 was a token verdict on a request and a credential verdict on the
  login.
- A refused token is CLEARED before the reactive recovery runs
  (`reauthenticate`: the 400/9004 names the token itself). With no
  stored credentials behind it the session is gone for good, and until
  21.3.3 nobody was told: the cleared token left the cycle's epilogue
  reading a client that had never signed in, so `onAuthenticationLost`
  never fired and the refresh stopped in silence (reproduced against
  api-core 2.4.2 in the kernel: a stored token, no credentials, a
  `400`/9004). api-core 2.4.3 announces it from the recovery itself;
  the clause "announces a session the server refuses when no
  credentials are stored" pins it on this dialect.
- `/login` returns `expire_at` in **epoch seconds**; it is persisted as
  an ISO 8601 instant (`expiry` setting) so `isSessionExpired` reads it
  back absolutely, timezone-free.
- **`resumeSession()` judges by the SIGN-IN ROUND-TRIP, never by the
  session** — two different failures both leave a live session
  standing, and only the round-trip separates them. An ACCEPTED
  sign-in whose enforced post-auth sync then threw IS a resume
  (answering `false` there had `initialize()` emit a spurious
  `onAuthenticationLost` over credentials that had just worked — the
  11.0.0 fix, still correct). A REFUSED sign-in over a session that
  predates the attempt is NOT: a `true` hands the caller the
  credential Gizwits has just rejected. They are distinguishable right
  there, with no heuristic: an accepted-sign-ins counter is bumped
  the instant the `doAuthenticate` hook resolves and compared across
  the call (16.0.0, the mechanism of melcloud-api 55.0.0; since 16.1.0
  the counter and the comparison live in the core's `SessionAPI` — this
  repo supplies only the hook). Do NOT restate this
  as "judge by the session": this repo INVENTED that shorthand in
  11.0.0, melcloud copied it in 54.0.0 and shipped the refused shape
  wrong. Here the wrong `true` never bit an internal path, because the
  reactive `reauthenticate` hook clears the refused token FIRST — right
  on Gizwits, where the 400/9004 names the token itself, and the OPPOSITE
  of melcloud's Classic, whose 401 can name an endpoint rather than
  the session — but `resumeSession` is PUBLIC, and a host calling it
  over a live token with refused stored credentials was told
  "resumed". What a refusal must NOT do is clear: the verdict changes,
  the stored session does not. The verdict, the accepted half, and the
  clearing dialect half are all kernel-pinned.
- **melcloud's 55.0.0 session fixes crossed the same day (16.0.0),
  decided per MECHANISM, never as a block.** The three verdicts:
  1. `RegistrySyncError` CROSSED. The wrap sits in the core's login
     epilogue, cause preserved (since 16.1.0; before the adoption this
     dialect inlined it, with no separate `enforceRegistrySync` hook —
     now `enforceRegistrySync` IS the hook, delegating to the
     propagating `#syncCycle`) — and a refused credential structurally
     CANNOT be wrapped, because the `doAuthenticate` hook throws before
     the cycle is ever spent. Exported from `src/errors/` and the root
     barrel like its siblings; since 16.1.0 the exported name IS the
     core's class, re-exported.
  2. The `resumeSession` single-flight CROSSED. com.heatzy boots with
     `shouldResumeSessionInBackground: true`, so the double-sign-in
     boot window (background `initialize()` vs the first request's
     session refresh) exists here identically. The deliberate
     asymmetry crossed with it and is REACHED the same way: a caller
     joining after the accepted sign-in, while the enforced cycle
     still runs, reads the determined verdict — the one real caller in
     that window is the `reauthenticate` hook, triggered by that very
     cycle's 400/401, and awaiting the shared promise would wait on its
     own caller.
  3. The `#isCredentialRefused` record CROSSED — after VERIFICATION,
     not by copying. melcloud justified the flag by "Classic never
     wipes on a refusal"; this dialect DOES wipe, but only on the
     REACTIVE path (`#reauthenticate` clears FIRST). The REFUSAL path
     is a different path and clears nothing (`authenticate`'s catch =
     `#armLoginBackoff` + rethrow, the 12.0.1 rule), so a refusal
     witnessed over a standing token was unreportable here identically
     — for the token's remaining life rather than forever, a
     difference of degree, not of kind. Two dialect adaptations, both
     deliberate: the record's guard excludes no throttle type (none
     exists here — see `twin.md`), and the record is consulted only
     in the sync-cycle epilogue (the core's `isSessionServable`), this
     dialect having no `ensureAuthenticated`.
