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

## Checking another library

**Probe:** Feed devalue-format references at values.length−1, values.length and far beyond it. Increase the number of invalid references while tracking time and internal array representation changes.

**Expected result:** Out-of-range indices are rejected before changing storage representation or repeatedly scanning. Rejection work should grow approximately with input size.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-81176
- https://github.com/advisories/GHSA-9rgm-9g3h-6x36
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/81xxx/CVE-2026-81176.json
