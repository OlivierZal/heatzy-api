# What differs from melcloud-api: the record

This library mirrors `melcloud-api`. Each entry is a difference kept on
purpose, or an episode in which the two drifted apart. Read it before a
mechanism or a fix crosses in either direction.

## Ledger (deviations from melcloud-api — deliberate verdicts, plus one recorded failure)

- **No `Result`/`safeRequest`**: every endpoint here is required-path
  (sync, mutations) — there are no best-effort getters like Classic
  reports or Home telemetry, so the Result machinery would be dead
  code. Reintroduce it from melcloud-api only with a real caller.
- **No rate-limit gate**: the Gizwits wire has never surfaced a 429;
  adding the gate without wire evidence is over-engineering. Since the
  SessionAPI adoption (16.1.0) the verdict is spelled as an omission:
  `HeatzyAPI` passes no `rateLimitHours`, so the core builds NO
  rate-limit rung at all — inherited machinery that is never
  constructed costs nothing and needs no local test.
- **No `AuthenticationThrottledError`**: no observed login-throttle
  error code on Gizwits; the single 15-minute login backoff covers
  rejected sign-ins. Corollary (16.0.0): the refusal record's guard is
  bare `instanceof AuthenticationError` — melcloud's throttle
  exclusion has nothing to exclude here, every `AuthenticationError`
  being definitive by construction. Since the SessionAPI adoption
  (16.1.0) both the guard and the throttle-widened backoff branch are
  the core's own code: the branch is inherited but never taken, because
  nothing on this wire ever constructs the throttle class — which also
  stays deliberately un-re-exported. `AuthenticationError` reaches this
  SDK as a bare forward in `src/errors/index.ts` (the per-file shim was
  folded into the barrel in 18.0.1): it had been a const + type PAIR
  while the core's doc hard-linked the throttle subclass (a link typedoc
  could not resolve from this package); api-core 1.2.0 names that
  subclass in code font precisely so the forward could return to a bare
  re-export.
- **Cadence: five seconds**, as in June. `DEFAULT_SYNC_INTERVAL = 5`
  was in SECONDS before the 10.0.0 rewrite, which renamed it
  `DEFAULT_SYNC_INTERVAL_MINUTES = 5` and silently made it five
  minutes (18.1.0's changelog blamed the api-core extraction; the
  constant already reads minutes at `v10.0.0`), so from com.heatzy
  23.0.0 to 23.3.5 a radiator changed from the device or the Heatzy app
  took up to five minutes to reach Homey. 18.1.0 restored the cadence (`5 / 60`
  minutes, spelled from two named constants). It is safe against a
  refresh overlapping a write only because api-core 1.7.1 parks the
  tick around every mutation and for a 3-second settle window after
  it — never re-shorten a cadence on a core that does not.
- **Failure reasons**: the transport seats `describeFailure`
  (`src/http/failure.ts`, through `HttpClientConfig.describeFailure`)
  so a thrown `HttpError` says what Gizwits said —
  `detail_message ?? error_message`, June's own precedence — and falls
  back to the status line when the body carries none. The reader sees
  the parsed body before redaction and copies only those two fields.
- **No `logLabel`**: a single client — nothing to disambiguate in
  logs. The core makes the label OPTIONAL and `HeatzyAPI` passes none,
  so every seat receives the host logger unwrapped and every line
  lands unprefixed in diagnostic reports, kernel-pinned.
- **Single `.` export**: one dialect → no `/classic`-style subpaths.
- **No `NoChangesError`**: an empty/no-op `setValues` resolves silently
  (V1 returns `{}`, V2+ skips the wire call) and still fires the sync
  notification. melcloud throws `NoChangesError` on an empty payload, but
  here the app-side `#sendUpdate` already guards on
  `Object.keys(updateData).length > 0` before calling, so no real caller
  hits the empty path — adding the error would be untested machinery.
- **Per-call header merge: inherited, not re-judged.** Pre-16.1.0 this
  entry read "no per-call header merge in `#dispatch`" — no Gizwits
  endpoint sends custom per-call headers, and melcloud's
  `configHeaders` merge would have been a dead, uncovered branch in a
  local dispatch. The dispatch is the core's now and DOES carry the
  general merge, covered by api-core's own suite; this SDK still never
  sends per-call headers, so the merge arm simply never fires here.
  The old verdict stands as a fact about the wire, not about the code.
- **Divergence episode, NOT a verdict (2026-08-21 → 2026-08-25)**: the
  `HttpError` redaction shipped here at its round-1, headers-only scope
  (13.0.1) and stayed there for four days while melcloud-api's second
  review round had already established — and documented — that
  headers-only "still leaked the credential": the `/login` body kept
  the account's username and password in clear text in every thrown
  error, under a changelog headline claiming secrets no longer
  traveled. The lesson: a fix to EITHER twin re-opens the question for
  BOTH, the same day — never let the siblings' security scopes drift.
  CLOSED by the `@olivierzal/api-core` extraction: the mechanism now
  lives once, and a redaction fix reaches both SDKs as one release
  plus a pin bump each.
- **Second divergence episode, also NOT a verdict (2026-08-30)**: the
  twin's 54.0.0 changelog cleared this repo in one line — "the heatzy
  twin has no equivalent exposure: its sync is per-device" — and that
  claim was false three ways over (15.0.0). "Per-device" describes the
  `/devdata` fan-out, not the `/bindings` listing that opens it, and the
  fan-out was the worst of the three exposures because a transient 5xx
  on one device denied the account too. The lesson generalizes the
  first: a fix to either twin re-opens the question for BOTH the same
  day, and a changelog line clearing the sibling is a claim to VERIFY
  against its code, never a verdict to inherit. Neither twin's owner
  may write the other's exemption.
- **Third divergence episode, closed in ONE DAY (2026-08-30 →
  2026-08-31)**: melcloud's 55.0.0 rejected the `resumeSession`
  verdict this repo still carried — the "judge by the session"
  shorthand born HERE in 11.0.0, copied there in 54.0.0 — and until
  16.0.0 the twin CONTRACT KERNELS pinned OPPOSITE verdicts for the
  same staged scenario (a refused re-sign-in over a standing session),
  a contradiction no single extracted `SessionAPI` could satisfy. The
  refinement crossed back the next day (16.0.0), which is what the
  first two episodes' lesson demands — and it extends that lesson in
  the one direction they never tested: it applies to fixes of ideas a
  twin EXPORTED, not only to mechanisms it copied. Being the
  shorthand's author is no exemption from re-importing its repair.
- **`FacadeManager.get(instance)` takes a definite entity** (21.0.0,
  2026-10-14): the three-rung overload ladder and its `undefined → null`
  rung were copied from melcloud-api's five-class manager without the
  reason (one entity class here), and the only production caller,
  com.heatzy's app, null-checks the registry lookup before calling.
  melcloud-api's `HomeFacadeManager` lost the same rung in 60.0.0.
- **No `idempotent` POST read** (21.1.0, api-core 2.1.0): the knob
  declares a POST that reads so the transient rung retries it like a
  GET (MELCloud Classic serves its reports over POST). Both validated
  reads here, `/bindings` and `/devdata`, travel over GET and get the
  rung — a 500/502/503/504, a failed connection or a request timeout,
  four retries with backoff — on their own; `/control`, the one POST,
  is a write and must never be replayed. Nothing to declare.
- **`TransportConfig` keeps its `{ timeoutMs }` arm** (verified
  2026-10-14): no host passes it, but it is the deliberate successor of
  `requestTimeout` (melcloud-api PR #1477, mirrored here) and the only
  public way to tune the timeout — the Gizwits base URL and application
  id are module-private, so a host could not build its own
  `HttpClient` instead. Documented in the README rather than removed.
