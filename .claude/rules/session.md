---
paths:
  - 'src/api/**'
  - 'src/http/failure.ts'
  - 'tests/heatzy-api-harness.ts'
  - 'tests/contracts/session-lifecycle.test.ts'
  - 'tests/unit/heatzy-api*.test.ts'
---

# Sign-in and session

The mechanism is api-core's `SessionAPI`; what stands here is the Gizwits
dialect. The record is `.claude/decisions/session.md`.

- Gizwits answers nearly every failure with HTTP `400`. Read the body's
  `error_code` (`GizwitsErrorCode`), never the status.
- A `401`, or a `400` with 9004 or 9006, names the token: the client signs
  in again and replays the request (`isTokenFailure`).
- A sign-in is refused by a `401`, or by 9005, 9020 or 9026 alone.
  Anything else is thrown as it came, and the core tries again a minute
  later. Never use the core's `toAuthFailure` there: its vocabulary is the
  token's.
- The sign-in carries no session (`authenticated: false`). Gizwits checks a
  token before the credentials, and refuses a right pair over a stale
  one.
- A refused token is cleared before the client signs in again, because the
  code names the token itself. MELCloud Classic does the opposite.
- A resume is judged by the sign-in round-trip, never by the session: a
  sign-in accepted whose sync then fails is a resume, and one refused over
  a token that still stands is not. A refusal clears nothing.
- `expire_at` arrives in epoch seconds and is stored as an ISO instant.
- The registry refreshes every five seconds. That is safe because the core
  holds the refresh around a write: never shorten it on a core that does
  not.
- There is no rate-limit gate, no throttle error and no log label: this
  wire has never answered a 429, and there is one client. `twin.md` says
  why each stays out.
- `session-lifecycle.test.ts` runs its clauses against the real client and
  mirrors melcloud-api's. A clause changes only when the behaviour is
  meant to.
