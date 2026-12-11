# devalue: Out-of-bounds index, quadratic parse

- **Library:** devalue
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-81176, GHSA-9rgm-9g3h-6x36
- **Class:** Algorithmic complexity / DoS
- **Affected:** < 5.9.2
- **Fixed:** 5.9.2
- **Severity:** Medium, CVSS 5.3
- **Published:** 2026-09-16
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

Out-of-bounds indices make `parse` take quadratic time.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-81176
- https://github.com/advisories/GHSA-9rgm-9g3h-6x36
