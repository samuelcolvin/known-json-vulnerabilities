# qri-io/jsonschema: additionalProperties/unevaluatedProperties bypass

- **Library:** qri-io/jsonschema
- **Ecosystem:** Go
- **IDs:** GO-2026-6941
- **Class:** Validation bypass
- **Affected:** All versions in the Go advisory
- **Fixed:** No known fixed version
- **Severity:** Not scored
- **Published:** 2026-11-23
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

Validation merges a nested object’s evaluated property names into the parent object’s state. A forbidden parent property can then be considered already evaluated merely because a child has a permitted property with the same name. This can bypass both `additionalProperties` and `unevaluatedProperties`. The Go advisory lists all versions with no known fix.

## Checking another library

**Probe:** Define a schema permitting child.x but forbidding additional root properties, then validate an instance containing both child.x and root x. Repeat with unevaluatedProperties and reordered members.

**Expected result:** Evaluated-property bookkeeping is scoped to each instance location; evaluating a child property cannot authorize a same-named parent property.

## Sources

- https://pkg.go.dev/vuln/GO-2026-6941
- https://github.com/qri-io/jsonschema/pull/133
