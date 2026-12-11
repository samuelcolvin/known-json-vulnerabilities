# devalue: ArrayBuffer hydration DoS

- **Library:** devalue
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-22775, GHSA-g2pg-6438-jwpf
- **Class:** Resource exhaustion / DoS
- **Affected:** 5.1.0 to < 5.6.2
- **Fixed:** 5.6.2
- **Severity:** High, CVSS 7.5
- **Published:** 2026-01-15
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

Hydrating `ArrayBuffer` values from crafted input exhausts memory.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-22775
- https://github.com/advisories/GHSA-g2pg-6438-jwpf
