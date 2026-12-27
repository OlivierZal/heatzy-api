# The boundary with api-core: the record

The dated record behind `.claude/rules/core-boundary.md`. A rule says what holds
now; an entry here says what was measured, and what was refused, on its
day. When the two disagree, the rule is right and this file is history.

The API-client MECHANISMS live in `@olivierzal/api-core` (exact pin,
production dependency): `SessionAPI` — the session lifecycle, the
login backoff, the logOut-epoch protocol, the single-flight refresh
and resume, the accepted-sign-ins verdict counter, the refusal record,
the request pipeline and the sync-cycle template — plus the HTTP
client and `HttpError` (whole-snapshot redaction seated in the
constructor), the redaction engine, the observability shells,
`LifecycleEmitter` and the one-line failure log (`logFailure`,
`isKnownFailure`, `failureCauseChain` — the sync cycle's and the
resume's lines are the core's, the per-device streak line this SDK's,
all three through it; exported since 21.2.0 as bare forwards from
`src/errors/index.ts`, beside the error family — the twin's home for
them too, melcloud-api 60.4.0 — and the root barrel, so the apps' own
cloud-failure lines take the same form through
their one SDK pin — this package is their only API boundary, and the
core never becomes a direct app dependency; `Logger`, the first
argument's type, travels on the root barrel too. A bare forward renders
the core's own doc, so that doc must resolve from this package — every
`{@link}` it carries names an export of this barrel and each symbol
carries its `@category`, which api-core 2.3.1's `failure-log` docs do
(`failureReason`, not exported here, is spelled in code font) — and
`errors.test.ts` holds the one clause that the three names reach
the root barrel as the core's functions), the resilience primitives,
`SyncManager`, the
temporal entry point, the time units, the `setting` and `syncDevices`
decorators (the latter in factory form, `@syncDevices()`, since
17.0.0) and the error family (`APIError`, `AuthenticationError`,
`RegistrySyncError`, and since 17.0.0 `ValidationError` — re-exported
here under unchanged public names so `instanceof` holds across the SDK
and the core alike; `parseOrThrow`, the zod boundary that constructs
`ValidationError`, stays here; `setting` stays on the root barrel too,
though melcloud-api exports none and no consumer imports it — an
asymmetry accepted 2026-09-14 rather than a major for a zero-consumer
symbol: a consumer may decorate its own persisted accessor with the
core's cleared-sentinel rule). Those modules used to be
melcloud-api's byte-identical twins ("edit both or neither"); the
divergence episode (`twin.md`) expired that discipline, and the extraction
replaced it. This repo keeps ONLY its protocol layer: the Gizwits
sensitive-key VOCABULARY (`src/observability/context.ts` builds the
one bound `redaction` engine; the `HttpClient` subclass seats it into
every thrown snapshot, and `HeatzyAPI` hands it to the core through
`SessionAPIOptions.redaction`, which seats it into the request/response
log lines the inherited dispatch emits — the seam this adoption caught
missing in the unreleased core and had fixed there BEFORE adopting,
now pinned through the real client in `heatzy-api.test.ts`), the
subclass options (`[401, 400]` as the auth-failure statuses, narrowed
by `isAuthFailure` to the Gizwits token codes since 21.3.0 — spelled
ONCE, into `super()`; the sign-in classifies its own refusal by the
credential codes, see `session.md`; NO `logLabel`; NO
`rateLimitHours`), the twelve dialect
hooks in `src/api/heatzy.ts`, the wire types, the schemas and the
facades; the directory barrels (`errors/`, `http/`, `resilience/`,
`decorators/`, `types/`) forward the core's names directly — the
one-line re-export shims that once sat between were folded in 18.0.1,
and the two local `APIError` subclasses extend the core's class through
the package specifier, never through the errors barrel (an eval-time
cycle under `class extends`). A mechanism change happens in api-core
and arrives here as a release + exact-pin bump PR; never re-implement
one locally. The moved mechanism
test suites live in api-core too — this repo's
`observability.test.ts`/`http-client.test.ts`/`heatzy-api-*.test.ts`
are thin vocabulary/wiring suites pinning what is OURS. The test
DOUBLES live there as well (api-core 1.3.0): the suites import `cast`,
`defined`, `mock`, `createLogger`, `createSettingStore`,
`createMockHttpClient`, `mockFetchResponse`, the `HttpError` factories
and the native-`Temporal` clock spies from
`@olivierzal/api-core/testing`, and `tests/helpers.ts` keeps only what
is this dialect's own (`createMockAdapter`; `mockResponse` was, until api-core 1.13.0's `mockHttpResponse` named the envelope the mechanism's) — never a
local copy of a core helper, the drift that subpath exists to end. The
subpath imports `vitest` and declares it nowhere (a peer, optional or
not, would put the test framework on the Homey that installs this SDK
as a production dependency), so `vitest` MUST stay a devDependency
here; the core's root barrel never re-exports the subpath, so shipped
code cannot reach it. The transport double is built from THIS repo's
`HttpClient` subclass — `createMockHttpClient(HttpClient, baseURL)`
takes the class — so the spy sits on the transport that seats the
Gizwits vocabulary, the one `buildTransport`'s `instanceof` accepts.

That crossing is DONE (16.1.0): `HeatzyAPI` subclasses the core's
`SessionAPI<SyncParams>`, its former private machinery deleted and its
protocol knowledge re-scoped onto the core's protected hooks. Its
witness is `tests/contracts/session-lifecycle.test.ts`, the twin of
melcloud-api's kernel of the same name: one clause table run against
the REAL client, never a synthetic subclass (a suite whose hooks are
`vi.fn`s proves the template calls its own hooks, not that `HeatzyAPI`
still behaves the same after the move). The kernel crossed
byte-identical except the ONE dispose clause its own comment demanded
be updated deliberately (the core carries melcloud's superset: the
retry guard is released too, inert on a disposed instance) — and its
header PRECONDITION held: `src/api/heatzy.ts`, `src/api/types.ts`,
`src/errors/`, `src/http/` and `src/resilience/` survive as this
repo's own paths, so every kernel import still resolves through them.
`heatzy-api-auth.test.ts` and friends went where the mechanism went:
what re-tested the core's lifecycle died here (api-core's suite owns
it), and the files remain as thin wiring suites over the Gizwits half.

Every clause is worded about the PER-DEVICE registry cycle (`/bindings`
plus its `/devdata` fan-out), the account-denial pair added in 15.0.0
included: a listing this SDK only partly models and a fan-out leg that
comes back unreadable each end in a SUCCESSFUL sign-in over exactly the
modelled devices — the listing half asserting the cycle's ONE
aggregated drop line verbatim (16.0.0), the fan-out half its per-device
line. The `drifted-registry`
outcome — the 200 the session survives and the registry does not — is a
`/bindings` body that is not a device list, the only whole-cycle
registry failure left and the shape melcloud's twin kernel already
stages; it used to be an unshipped `product_key`, which the boundary now
absorbs. Since 16.0.0 the twin tables pin the SAME `resumeSession`
verdicts — the refused-re-sign-in flip that unblocked the extraction —
plus the 55.0.0 crossings: the `RegistrySyncError` wrap pair (failure
wrapped with its cause preserved; a refused credential never wrapped),
the refusal-record episode (loss surfaced once per settling cycle over
a standing token, recovery announced on the next accepted sign-in, a
transport blip recording nothing), and the `resumeSession`
single-flight rows. Four clauses held divergences the extraction had to
handle deliberately rather than silently, and each was settled the way
its clause demanded: `[Symbol.dispose]` used to release the sync timer
but NOT the retry guard — the core carries melcloud's superset, and the
16.1.0 adoption updated that ONE clause in a commit that says so (the
only kernel byte that changed in the move; the flip is inert on a
disposed instance); no log label is passed anywhere, so every line
arrives unprefixed and the core's OPTIONAL `logLabel` stays unset here;
the auth-failure vocabulary is `[401, 400]`, each status pinned by its
own row (the 400 one carrying the 9004 body; a 400 naming no token is
pinned in the auth wiring suite); and the reactive `reauthenticate` hook clears the refused
token FIRST, pinned as the dialect-specific half opposite melcloud's
non-clearing Classic. The kernel also closes with three DECLARED
ABSENCES — the login-throttle window, the rate-limit gate, and the
mid-ladder probe — each naming the two expressions that make the claim
checkable, so a quarantine can never hide a harness limitation the way
melcloud's first cut did.

Since melcloud-api 62.4.1 the twin tables also pin what the boot-time
probe JUDGES: a persisted session the server accepted is reused without
a sign-in when its registry cannot be read, and no loss is announced
over it when no credentials are stored. melcloud's Home dialect judged
on the registry as well and signed in again there, at every start (at
every request for a host whose client lives one request).
`reuseSucceeded()` here has always answered on the token, so the two
clauses crossed green; they were seen red against a `reuseSucceeded()`
that answers `false`.

The README states the pipeline to a consumer as BEHAVIOUR, and the
figures behind it are the core's, not this repo's: re-read them against
the pinned core on every api-core bump, never from memory. `HeatzyAPI`
gets two rungs, outermost first: the auth retry (`AuthRetryPolicy`: one
re-login, then one replay; the one-second `RetryGuard` cooldown,
`DEFAULT_AUTH_RETRY_COOLDOWN_MS`, grants that rung once per window and
lets an auth failure inside it through as it is, so a credential
refused again and again cannot spin), then, on reads only, the
transient retry
(`DEFAULT_TRANSIENT_RETRY_OPTIONS`: four retries, a 1 s delay doubling
under a 16 s cap that four retries never reach, 25 % jitter). The
session refreshes five minutes ahead of its expiry
(`SESSION_REFRESH_AHEAD_MS`), so that no request pays the
re-authentication round-trip on its critical path. Beside them: the
15-minute login backoff and the one-minute resume retry
(`LOGIN_BACKOFF_FAILURE_MS`, `RESUME_RETRY_AFTER_FAILURE_MS`), the
3-second settle window after a write (`SYNC_SETTLE_MS`), the
five-minute failure reminder (`FAILURE_REMINDER_INTERVAL_MS`) and the
4 KiB bound on a logged body (`MAX_LOGGED_BODY_BYTES`). Only two
figures are this repo's own, both in `src/api/heatzy.ts`: the
five-second cadence (`DEFAULT_SYNC_INTERVAL_SECONDS`) and the 30-second
request timeout (`DEFAULT_TIMEOUT_MS`).
