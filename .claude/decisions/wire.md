# The wire boundary: the record

The dated record behind `.claude/rules/wire.md`. A rule says what holds
now; an entry here says what was measured, and what was refused, on its
day. When the two disagree, the rule is right and this file is history.

- Wire-format types mirror the Gizwits API verbatim: snake_case and
  mixed keys (`dev_alias`, `derog_mode`, `cur_tempH`, `LOCK_C`) — do
  not rename them to satisfy style rules. The eslint overlay carries
  one anchored wire-naming entry (snake or mixed case, plus `LOCK_C`),
  scoped to `src/types/heatzy.ts` and `src/validation/schemas.ts`.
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
