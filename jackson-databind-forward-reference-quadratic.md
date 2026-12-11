# jackson-databind: Quadratic forward-reference completion

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-91777, GHSA-cxp5-3px4-pw24
- **Class:** Algorithmic complexity / DoS
- **Affected:** See advisory
- **Fixed:** See advisory
- **Severity:** High, CVSS 7.5
- **Published:** 2026-09-22
- **Category:** JSON library

## Details

Completing object-id forward references takes time quadratic in the number of references.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-91777
- https://github.com/advisories/GHSA-cxp5-3px4-pw24
