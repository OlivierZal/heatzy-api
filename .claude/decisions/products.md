# The product generations: the record

The dated record behind `.claude/rules/products.md`. A rule says what holds
now; an entry here says what was measured, and what was refused, on its
day. When the two disagree, the rule is right and this file is history.

- Product generations resolve from opaque `product_key` hashes
  (`src/constants.ts`); V3 devices identify as V2, Onyx and Shine as
  Glow. An unknown key throws — extend the map when Heatzy ships a new
  product, with the PDF added to `references/`. `isModelledProduct` is
  the non-throwing form the listing boundary asks FIRST, so an
  unextended map costs that one radiator and never the account.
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
