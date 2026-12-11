# jackson-databind: Incomplete fix of CVE-2026-54514 for InetAddress

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-77310, GHSA-vvgp-rfg2-7rr6
- **Class:** SSRF / information disclosure
- **Affected:** See advisory
- **Fixed:** See advisory
- **Severity:** Medium, CVSS 5.3
- **Published:** 2026-08-21
- **Category:** JSON library

## Details

The fix for CVE-2026-54514 did not cover `InetAddress`, which still resolved names eagerly.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-77310
- https://github.com/advisories/GHSA-vvgp-rfg2-7rr6
