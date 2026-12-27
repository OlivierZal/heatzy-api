---
paths:
  - 'src/entities/**'
  - 'src/api/heatzy.ts'
  - 'src/facades/{device,manager}.ts'
  - 'tests/unit/{device-registry,facades,heatzy-api-sync}.test.ts'
---

# The device registry

The record is `.claude/decisions/registry.md`.

- A facade holds its device's id and product, never the entity, and asks
  the registry at each access. A sign-out empties the registry and the
  next sync builds new entities, while a host keeps its facade for the
  life of the device.
- A device the registry no longer holds throws `EntityNotFoundError`.
  `exists` asks without throwing.
- The cycle, `/bindings` then one `/devdata` per device, fails device by
  device: each entry is validated apart in `HeatzyAPI.list`, and the reads
  settle one by one. An accepted sign-in enforces that cycle, so anything
  that fails it whole reads as "cannot sign in". Only a `/bindings` body
  that is no device list does.
- What the listing drops is one line per cycle that names every device,
  and tells a malformed entry from an unknown `product_key`. Never drop in
  silence.
- A device whose reads keep failing is one streak (`FailureStreaks`), at
  five seconds a cycle. Its reason is the paths that failed, never the
  values received. `logError` holds back the core's own line for a device
  whose streak is open.
