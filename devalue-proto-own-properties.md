# devalue: __proto__ own properties

- **Library:** devalue
- **Ecosystem:** JavaScript
- **IDs:** GHSA-mwv9-gp5h-frr4
- **Class:** Prototype pollution
- **Affected:** < 5.6.4
- **Fixed:** 5.6.4
- **Severity:** Low
- **Published:** 2026-03-12
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

Objects with an own `__proto__` property are mishandled, allowing prototype pollution.

## Sources

- https://github.com/advisories/GHSA-mwv9-gp5h-frr4
