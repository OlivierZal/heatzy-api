# CLAUDE.md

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

## Domain gotchas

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
- Wire-format types mirror the Gizwits API verbatim: snake_case and
  mixed keys (`dev_alias`, `derog_mode`, `cur_tempH`, `LOCK_C`) — do
  not rename them to satisfy style rules. The eslint overlay carries
  one anchored wire-naming entry (snake or mixed case, plus `LOCK_C`),
  scoped to `src/types/heatzy.ts` and `src/validation/schemas.ts`.
- `/login` returns `expire_at` in **epoch seconds**; it is persisted as
  an ISO 8601 instant (`expiry` setting) so `isSessionExpired` reads it
  back absolutely, timezone-free.
- Product generations resolve from opaque `product_key` hashes
  (`src/constants.ts`); V3 devices identify as V2, Onyx and Shine as
  Glow. An unknown key throws — extend the map when Heatzy ships a new
  product, with the PDF added to `references/`. `isModelledProduct` is
  the non-throwing form the listing boundary asks FIRST, so an
  unextended map costs that one radiator and never the account.
- **A facade holds its device's ID, never the entity.** `DeviceRegistry`
  destroys object identity on the two paths it owns: `syncDevices` ends
  with `#prune`, which deletes every id absent from the listing, and
  `#upsertDevice` rebuilds an absent entry with `new Device(...)` rather
  than reviving the old one — and `clearRegistry()` is a full prune
  (`syncDevices([], {})`), reached from the core's `logOut()` and from a
  raced sign-out in the sync epilogue. Identity therefore survives an
  UPSERT and not a PRUNE. Until 18.0.0 the facade captured the object in
  its constructor, so the ordinary fix for a stuck account — log out,
  sign back in — detached every facade a consumer held, permanently:
  com.heatzy memoizes its facade for the life of the device and never
  clears it, so the device froze while its writes still went out. The
  facade now keeps `id` and `product` alone and resolves the entity per
  access through `HeatzyAPIAdapter.getDeviceById`, so it FOLLOWS the
  rebuild; a device the registry no longer holds throws
  `EntityNotFoundError`, with the non-throwing `exists` beside it for
  consumers that keep a cached reference. The registry's own class doc
  used to promise the opposite ("object identity is preserved across
  syncs so facade references remain valid") — true of the upsert branch,
  false of the prune branch in the same method. melcloud-api fixed the
  same shape on both its dialects and the fix never crossed here: the
  transversal axis again.
- **The registry cycle degrades per device, at the boundary.** The
  cycle (`/bindings` + one `/devdata` read per binding) is reached from
  the ENFORCED post-auth sync, which propagates — so anything that
  failed the cycle as a block read as "cannot sign in at all". Three
  such blocks were fixed in 15.0.0: the atomic `/bindings` array, the
  `Promise.all` fan-out, and `getProduct`'s throw inside the `Device`
  constructor. Entries are now validated and dropped ONE BY ONE at the
  listing boundary (`HeatzyAPI.list`), and the fan-out settles leg by
  leg (`Promise.allSettled`) feeding the registry the `undefined` it
  documents. `DeviceRegistry` runs no guard of its own — it builds a
  model per entry — so the boundary is what it relies on. Listing
  drops are reported as ONE aggregated line naming every dropped
  device with its verdict — never one line per entry, because the
  listing carries every device of the account on every cycle and a
  listing-wide regression must not storm the host logger exactly when
  the diagnostic report most needs to stay readable (16.0.0, the shape
  melcloud-api settled under the identical rationale in its 54.0.0).
  The two verdicts stay worded APART inside that line: a malformed
  entry means the schema is wrong, an unresolved `product_key` means
  the product map is stale, and an undifferentiated drop would leave
  one indistinguishable symptom. Only an envelope that is not a device
  list still fails the whole cycle.
- **Failures are reported as STREAKS, not per cycle** (19.0.0). 16.0.0
  kept one line per failed `/devdata` read because its volume was
  "bounded by the failed reads" — a premise reasoned at a five-minute
  cadence (288 cycles a day). 18.1.0 moved the cadence to five seconds
  and left the line alone: one stuck device became 17,280 full error
  entries a day, and a schema regression hits every device of a
  generation, so the failed reads DID grow with the listing. A streak
  is the core's `FailureStreaks` (public since api-core 1.9.0), one
  instance for the device reads (subject: the `did`) and the `/bindings`
  drops (subject: `/bindings`): reported when it opens (full line — the
  failure and its cause chain spelled on that ONE line through the
  core's `logFailure`, no stack: a timed-out `/devdata` read must not
  print the transport's frames under every opening line, while a
  programming error alone keeps the stack that locates it), when its
  reason changes, and at most every five
  minutes while it stands — the core's WINDOW, not a count; the sixty
  identical cycles this SDK once counted were five minutes only at the
  default cadence — then closed by one `log` line counting the whole
  episode. A streak's identity is `streakReason`: the failing PATHS for
  a zod refusal (`describeRefusedPaths` — the message names the values
  received, and a drifting value must not reopen the streak on every
  read), otherwise the core's `failureReason`. The core streaks the HTTP
  subject on its own too, so `HeatzyAPI` overrides `logError` to hold
  back every pipeline line for a device whose streak is open here — its
  five-minute reminder, and its opening line when a schema refusal had
  opened the device's streak first (the reason-change clause pins it).
  The pipeline's opening line when it opens the episode, and its
  recovery line, are written. The state lives in the core's class, in
  memory, stored BEFORE the line is written (a throwing host logger
  never loses it); a device that leaves the listing ends its streak
  silently (the previous listing is diffed against the current one), and
  a sign-out clears every streak. Until 20.1.0 this SDK carried its own
  copy of the mechanism, written the day before the core shipped it —
  the hand-mirrored twin the core exists to end.
- **A READ checks wire TYPES, not a vocabulary; `null` answers the
  unmodelled** (19.0.0). The 10.0.0 rewrite put closed literals on
  `com_temp` (0|50|100, copied from a 2024 enum that read the vendor
  doc's example points as the whole set) and `cur_mode` (six Latin
  labels). Gizwits declares `com_temp` a calibration register (0–100
  on the Pro, 0–255 on the Glow family) and the Glow family's
  `cur_mode` a number, and the V1 Pilote's `mode` enum in Chinese:
  every Glow, Onyx, Shine, calibrated Pro and V1 failed its whole read
  from com.heatzy 23.0.0 on, silently re-registered as "not found"
  after any restart. melcloud-api's doctrine was right and this SDK
  had not followed it: new wire vocabulary must never break a
  consumer's sync. So `com_temp` is a number, `cur_mode` a label, a
  number or `null`, `derog_mode` an integer (the wire allows 4 and 5,
  no document defines them), and the facades read them through
  `isMode` / `isDerogationMode`. `mode` stays the ONE closed literal:
  it is the write vocabulary, every spelling the vendor PUBLISHES for a
  reported mode is translated ahead of it (`modeLabels`: the V1 Chinese
  labels, and the `off` the 2020 API document lists for index 3 where
  the 2018 one spells `stop` — one state, two vendor spellings, and not
  a power switch: `on_off` is its own register), and a label it cannot
  map is a real protocol change worth a failed read. A SWITCH is read
  in any of its three declared forms (`0`/`1`, `bool`, or the `off`/`on`
  labels of an enum-declared datapoint — a Pilote Pro answered its
  documented-`Bool` `temp_set_step` with the string `off`, report
  f6f78df8) and written as `0`/`1`. Test with FIELD payloads
  (`tests/fixtures.ts` `field*`, verbatim from a real account), never
  only with synthesized ones: the synthesized Glow fixture carried
  `com_temp: 50` and no `cur_mode`, which is how the regression passed
  a 100 % suite for two months.
- **The products' own DECLARATIONS are public, and they settle every
  vocabulary question** (2026-09-18). `GET https://euapi.gizwits.com/app/datapoint?product_key=<key>`
  with the header `X-Gizwits-Application-Id: c70a66ff039d41b4a220e198b0fcc8b3`
  — the app id already in this repo — answers each product's datapoint
  table: `data_type` (`bool`, `enum`, `uint8`, `uint16`), the enum's
  LABELS, the uint's min/max, and whether it is writable. No user
  credential is involved. Read it BEFORE closing any vocabulary or
  widening any range; the twelve modelled keys were measured this way
  and the results are the reason `mode` keeps its closed set while
  every read register does not: `mode` is `enum [cft, eco, fro, stop]`
  on the Glow and the Shine, the same plus `cft1, cft2` on the Onyx, on
  every Pilote from the second generation and on the Pro, the four
  Chinese labels on the V1 (the twelve keys re-read 2026-11-22: the
  Onyx declares the two, which the first reading had left with the Glow
  family) — and `off` is declared NOWHERE (the 2020 vendor document
  publishes it; the alias is insurance against a spelling, not a
  declaration). A declaration says what the wire accepts, not what a
  radiator does with it. WHICH modes a product has is the vendor's
  documentation to say (its data-point description of each product and
  its guide to the Pilote generations, read 2026-11-23): `cft1` and
  `cft2` reach the fourth-generation Pilote, the Pro and the Glow
  family, and not the second- and third-generation Pilotes that declare
  them. That documentation is approximate on key names and values, so
  the wire's vocabulary is read from the declarations and features from
  the documentation, never one for the other. Two products stand
  between the two: the Glow and the Shine are documented with `cft1`
  and `cft2` and declare neither, untested on a device. `Mode` stays
  one closed set for every product here, and which modes a host offers
  per product is the host's choice (com.heatzy follows the vendor's
  documentation).
  `cur_mode` is
  `uint8 0..10` on the Glow family and an enum on the Pro; `com_temp`
  is `0..255` there and `0..100` on the Pro; `derog_mode` is `0..5` on
  the Glow family and the Pro but `0..2` on every Pilote; the switches
  are `bool` (`on_off`, `window_switch`), `uint8 0..1` (`lock_switch`,
  `timer_switch`, `LOCK_C`) — and the one enum-declared switch,
  `temp_set_step` on the Pro, is what answered the string `off` in
  report f6f78df8. Three declared attributes stay UNMODELLED on
  purpose, each for a stated reason: `temp_set_step` (writable, its
  polarity unknown — the vendor says the step toggles between 1 °C and
  0,5 °C but never which label is which), `Heating_state` (read-only
  `bool` whose NAME says "heating" while the vendor's own description
  says "the target temperature has been reached" — opposite meanings),
  and the Glow family's `power_cnt`/`power_dataH`/`power_dataL` (no
  documented semantics at all). Each needs a field observation, not a
  guess.
- **A refused payload names what was received, only where no
  credential rides** (19.0.0). zod keeps no input in its issues, and
  enabling its `reportInput` would print a container's whole subtree —
  the login body (the token) or a `/bindings` list (each passcode).
  `parseOrThrow` walks the raw payload itself and describes PRIMITIVE
  values only, and only under `shouldReportReceived`, which the
  `/devdata` read alone passes. The message names the paths; the issues
  stay in the ZodError `cause`, printed once.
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
     exists here — see the Ledger), and the record is consulted only
     in the sync-cycle epilogue (the core's `isSessionServable`), this
     dialect having no `ensureAuthenticated`.
- V1 products speak a positional `raw: [1, 1, mode]` triplet on
  `/control` and only accept the four base modes; every other
  generation posts named `attrs`. The base facade owns the V1 dialect,
  `DeviceV2Facade.control` the named one.
- Glow splits temperatures across two registers (`tempH` hundreds bit,
  `tempL` remainder in tenths of °C); Pro uses single `*_temp` registers
  in tenths. `getTargetTemperature` (utils) builds the right payload.
- **A product's CAPABILITY lives in the type, on the facade that owns
  it** (20.0.0). `derog_mode` was typed `DerogationMode` for every
  product, so `glow.setValues({ derog_mode: presence })` compiled — and
  the presence detection is documented on the Pilote Pro ALONE (`Enum
(0-3)`, its sensor driving it), where every other generation, the Glow
  family included, documents `Enum (0-2)`. The public write surface
  (`PostAttributes`) therefore carries `CommonDerogationMode`, and
  `DeviceProFacade.setValues` alone widens to `ControlAttributes`, the
  transport's shape. The guarantee is exactly FACADE-wide: the transport
  stays at the wire's vocabulary on purpose — `HeatzyAPI.updateValues`,
  the adapter, the exported `DevicePostData` and the protected
  `applyValues`/`control` seam must carry presence for the Pro's own
  write to reach the wire — so a consumer that bypasses a facade, or
  subclasses one, still can. What com.heatzy's driver held by convention
  is now the compiler's on the surface every consumer uses. The
  technique is THIS wire's and does not cross to melcloud-api: here the
  schema itself varies per generation — different KEYS (`cft_temp`
  against `cft_tempH`/`cft_tempL`, `lock_switch` against `LOCK_C`) and
  different VALUE encodings (`cur_mode` a label on the Pro, a number on
  the Glow family) — over a product identity that is STATIC, resolved
  once from `product_key` at construction and already shaped as a facade
  hierarchy. MELCloud's Classic ATW is the opposite: ONE uniform payload
  for every unit, every Zone 2 field present on all of them, and a FLAG
  inside it (`HasZone2`) saying whether they mean anything. A flag read
  at runtime cannot become a type without a per-unit generic, which is
  why melcloud expresses that capability as a nullable read (`zone2`)
  and keeps its write guards at runtime. Before crossing a capability
  fix between the twins, ask which of the two shapes carries the
  capability. Do NOT reach for a runtime range check instead:
  the declarations answer `uint8 0..5` on the Glow family and the Pro
  alike, so encoding them would AUTHORISE presence on a Glow — a
  declared range is a register's width, the vendor's sheet is the
  capability. One decorated write seam remains
  (`DeviceFacade.applyValues`, protected): the public signatures narrow,
  the echo merge and the sync notification exist once.
- Derogation semantics live in the `Device` entity: boost ends after
  `derog_time` minutes, vacation after `derog_time` days, presence runs
  a countdown keyed off the _reported_ `cur_mode` (comfort 90 min,
  comfort−1 60, comfort−2 30). Every other code opens NO window: off,
  and the 4 and 5 the wire allows without any document defining them
  (they used to fall through to vacation). A non-label `cur_mode`
  clears the countdown. `references/` holds the vendor PDFs.
- Secrets never travel inside a thrown error. `HttpError` redacts its
  whole snapshot at construction — request headers, BODY and query
  parameters, plus the response headers and body — because that object
  reaches every host logger and lands verbatim in the diagnostic
  reports users paste into issues. The body matters as much as the
  header: `/login` posts the account's username and password, so a
  header-only redaction still leaked the credential on every rejected
  sign-in. Redaction sits in the constructor rather than at the
  logging sites so no future call site can reintroduce the leak; the
  sensitive-key vocabulary is bound ONCE, into the `redaction` engine
  `src/observability/context.ts` builds, and that one engine is what
  the core's call loggers (handed over through
  `SessionAPIOptions.redaction`), the `HttpClient` subclass and
  `HttpError` all share — never re-declared, and never wrapped: the
  module exports the engine alone. The RESPONSE counts too, headers and body: an
  upstream echoes the credential it just rejected, which is why
  `response.data` is typed `unknown` — a failed body is a diagnostic
  payload, never a contract. What the retry policies read
  (`retry-after` and friends) passes through untouched. When a wire
  field names a credential, extend the ONE vocabulary in context.ts.
- **Personal data is the SECOND tier of that same engine, declared
  apart, blanked alike** (20.2.0, api-core 1.10.0). The core's dispatch
  prints every `/bindings` body whole at `log` level — a report needs
  it — so a diagnostic report pasted into a public issue reproduced the
  name the user typed for each radiator, while every SDK-authored line
  (the aggregated drop line, the streak lines) already obeyed the rule
  melcloud-api states as "type and id only, never a user-entered
  string". The engine is a key-name vocabulary and the core knows no
  wire's field names, so the declaration is this SDK's:
  `createRedaction(EXTRA_SENSITIVE_KEYS, { personalDataKeys })` in
  `src/observability/context.ts`, where `PERSONAL_DATA_KEYS` is
  `['dev_alias', 'mac']` — the device name its owner typed
  (`Device.name`), and since 20.3.0 the module's MAC address, which
  the vendor's 2020 bindings contract lists beside `did` (a unique
  device identifier the Article 29 Working Party treated as personal
  data, Opinion 13/2011; declared on the contract alone — no fixture
  carries it — since blanking a key the wire never carries costs
  nothing), both matched in any casing. Kept in the dumps by that
  rule: `did` and
  `product_key` (identifiers) and `product_name` (the vendor's label),
  which a report needs to tell a Pilote from a Glow. `remark`, the
  free-text device remark the 2020 vendor document lists beside
  `dev_alias` (and takes as free text on the alias-update endpoint, so
  a person CAN write it), and `dev_label`, the voice-control tags listed
  beside them, are deliberately NOT declared: this SDK types neither, no
  fixture or scrubbed dump in the repo has ever carried either, and the
  vendor's own listing example holds a machine-written
  `range=…|gid=…|groupname=…` string (the `groupname=` slot is where a
  user-named group would ride) and an empty tag list — declare them the
  day a field `/bindings` answer shows them. The
  one engine carries both tiers to every seat (the dispatch lines, the
  `HttpError` snapshot), so no new seat exists and the credential tier
  is untouched (the personal tier can only ever ADD). Pinned in
  `observability.test.ts` (both tiers on one `/bindings` dump),
  `heatzy-api.test.ts` (the core's response line through the real
  client) and `http-client.test.ts` (the thrown snapshot). When a wire
  field carries a user-entered string, extend THAT tier, never the
  credential one — the two answer different rules.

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

## Mechanism boundary (@olivierzal/api-core)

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
divergence episode above expired that discipline, and the extraction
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
credential codes, see Domain gotchas; NO `logLabel`; NO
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
  doctrine and its reasons are this file's, the workflow is
  CONTRIBUTING.md's. Nothing compiles or lints its examples (the lint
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
  figures, the request timeout apart (the last paragraph of "Mechanism
  boundary" says where each one lives).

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
