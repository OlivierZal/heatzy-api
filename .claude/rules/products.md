---
paths:
  - 'src/facades/**'
  - 'src/entities/device.ts'
  - 'src/{constants,utils}.ts'
  - 'tests/contracts/no-changes.test.ts'
  - 'tests/unit/{constants,device-entity,facades,utils}.test.ts'
---

# The product generations

The record is `.claude/decisions/products.md`. The vendor's documents are
in `references/`.

- An unknown `product_key` throws. When Heatzy ships a product, extend the
  map of `src/constants.ts` and add the vendor's document. The listing
  asks `isModelledProduct` first, so that a stale map costs one radiator
  and never the account.
- V1 is written with a positional `raw` triplet and takes four modes. Every
  later generation takes named `attrs`. `DeviceFacade` owns the first
  dialect, `DeviceV2Facade` the second.
- A Glow splits each temperature over two registers, and the Pro holds it
  in tenths in one. `getTargetTemperature` builds the right payload.
- What a product can do is in the types, on the facade that owns it: the
  presence derogation is on `DeviceProFacade.setValues` alone. Never put a
  run-time check on a declared range in its place: the range is a
  register's width, and the vendor's sheet is the capability.
- That guarantee stops at the facades. `HeatzyAPI.updateValues` keeps the
  whole vocabulary of the wire, which the Pro's own write needs.
- Every `setValues` ends in `applyValues`, the one write seam: it merges
  the echo and notifies the sync.
- A derogation's end is computed in `Device`: a boost counts minutes, a
  vacation days, presence counts down from the mode the device reports.
  Any other code opens no window.
- An empty write resolves and notifies all the same: there is no
  `NoChangesError` here.
