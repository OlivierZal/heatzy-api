---
paths:
  - 'src/{types,validation}/**'
  - 'src/constants.ts'
  - 'tests/fixtures.ts'
  - 'tests/unit/{constants,validation}.test.ts'
---

# The wire boundary

The record is `.claude/decisions/wire.md`.

- Wire names stay Gizwits', mixed spellings included (`cur_tempH`,
  `LOCK_C`).
- A read checks types, never a vocabulary: a value nobody modelled reads
  `null` through the facades, and never fails the read. `mode` is the one
  closed set, since it is what the wire is written with.
- A switch is read in its three declared forms (`0` and `1`, a boolean,
  `off` and `on`) and written as `0` or `1`.
- Before closing a set or widening a range, read the product's own
  declaration. It needs no account:
  `https://euapi.gizwits.com/app/datapoint?product_key=<key>`, with the
  `APPLICATION_ID` of `src/api/heatzy.ts` in the
  `X-Gizwits-Application-Id` header. It says what the wire accepts. What a
  radiator does with it, and which modes a product has, is the vendor's
  documentation to say. Never read one for the other.
- `temp_set_step`, `Heating_state` and the Glow's power registers stay
  unmodelled: each needs an observation on a device, not a guess.
- Test with payloads taken from the field (`field*` in
  `tests/fixtures.ts`), never with made-up ones alone: a made-up Glow hid
  a broken read for two months.
- A refused payload names its paths. It names the values received for
  `/devdata` alone, primitives only: a login body holds the token, and
  `/bindings` each device's passcode.
- A new field may be a secret or personal: `redaction.md`.
