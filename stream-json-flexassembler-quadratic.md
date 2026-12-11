# stream-json: FlexAssembler is O(depth²)

- **Library:** stream-json
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-114129, GHSA-jj87-hc4r-jwfw
- **Class:** Algorithmic complexity / DoS
- **Affected:** 2.0.0 to 3.6.0
- **Fixed:** 3.7.0
- **Severity:** Medium, CVSS 6.2
- **Published:** 2026-10-22
- **Category:** JSON library

## Details

`FlexAssembler` costs time quadratic in nesting depth.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-114129
- https://github.com/advisories/GHSA-jj87-hc4r-jwfw
