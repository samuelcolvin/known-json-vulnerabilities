# stream-json: Assembler prototype pollution

- **Library:** stream-json
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-104183, GHSA-mjw6-4jj6-33hc
- **Class:** Prototype pollution
- **Affected:** < 3.6.0
- **Fixed:** 3.6.0
- **Severity:** Medium, CVSS 5.1
- **Published:** 2026-10-05
- **Category:** JSON library

## Details

`Assembler` assigns `__proto__` keys onto the objects it builds.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-104183
- https://github.com/advisories/GHSA-mjw6-4jj6-33hc
