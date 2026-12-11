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

## Checking another library

**Probe:** Use the path-writing/value API with prototype-sensitive path segments and a harmless sentinel; compare reads with writes and inherited with own properties.

**Expected result:** The setter cannot reach a global prototype through path traversal. Evaluating a read-only path and mutating through a path are separate attack surfaces.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2025-61140
- https://github.com/advisories/GHSA-6c59-mwgh-r2x6
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2025/61xxx/CVE-2025-61140.json
