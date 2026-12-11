# devalue: Memory DoS in parse

- **Library:** devalue
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-22774, GHSA-vw5p-8cq8-m7mv
- **Class:** Resource exhaustion / DoS
- **Affected:** 5.3.0 to 5.6.1
- **Fixed:** 5.6.2
- **Severity:** High, CVSS 7.5
- **Published:** 2026-01-15
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

Crafted input to `parse` allocates far more memory than its size.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-22774
- https://github.com/advisories/GHSA-vw5p-8cq8-m7mv
