# The device registry: the record

The dated record behind `.claude/rules/registry.md`. A rule says what holds
now; an entry here says what was measured, and what was refused, on its
day. When the two disagree, the rule is right and this file is history.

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
