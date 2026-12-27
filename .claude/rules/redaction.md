---
paths:
  - 'src/{http,observability}/**'
  - 'src/{types,validation}/**'
  - 'tests/unit/{http-client,observability}.test.ts'
---

# Redaction

The engine is api-core's. The vocabulary is ours, bound once in
`src/observability/context.ts` and handed to every seat. The record is
`.claude/decisions/redaction.md`.

- A new wire field that names a secret joins the credential keys. One that
  a person typed, or that identifies a person or a home, joins
  `PERSONAL_DATA_KEYS`, today `dev_alias` and `mac`. Never filter at a log
  site.
- Kept in clear: `did`, `product_key` and `product_name`, which a report
  needs to tell one radiator from another.
- `remark` and `dev_label` are not declared: no answer has carried them.
  Declare them the day one does.
- `response.data` is typed `unknown`: a failed body is a diagnosis, never
  a contract, and it may echo the credential just refused.
