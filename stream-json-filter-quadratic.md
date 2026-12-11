# stream-json: Filter is O(depth²)

- **Library:** stream-json
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-71429, GHSA-528h-pc64-c93x
- **Class:** Algorithmic complexity / DoS
- **Affected:** ≤ 3.4.0
- **Fixed:** 3.5.0
- **Severity:** Medium, CVSS 6.2
- **Published:** 2026-09-03
- **Category:** JSON library

## Details

Filter processing costs time quadratic in nesting depth.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-71429
- https://github.com/advisories/GHSA-528h-pc64-c93x
