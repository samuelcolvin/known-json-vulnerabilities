# jsonpath (npm, dchester): Prototype pollution

- **Library:** jsonpath (npm, dchester)
- **Ecosystem:** JavaScript
- **IDs:** CVE-2025-61140, GHSA-6c59-mwgh-r2x6
- **Class:** Prototype pollution
- **Affected:** < 1.2.0
- **Fixed:** 1.2.0
- **Severity:** Medium, CVSS v4 6.6 (NVD 9.8)
- **Published:** 2026-01-28
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

Assignments through JSONPath expressions can reach `Object.prototype`.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2025-61140
- https://github.com/advisories/GHSA-6c59-mwgh-r2x6
