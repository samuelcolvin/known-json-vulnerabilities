# qri-io/jsonschema: additionalProperties/unevaluatedProperties bypass

- **Library:** qri-io/jsonschema
- **Ecosystem:** Go
- **IDs:** GO-2026-6941
- **Class:** Validation bypass
- **Affected:** Not stated
- **Fixed:** Not stated
- **Severity:** Not scored
- **Published:** 2026-11-23
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

Some instances pass validation despite properties forbidden by `additionalProperties` or `unevaluatedProperties`.

## Sources

- https://pkg.go.dev/vuln/GO-2026-6941
