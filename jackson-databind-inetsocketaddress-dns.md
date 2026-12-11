# jackson-databind: InetSocketAddress eager DNS lookup

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-54514, GHSA-hgj6-7826-r7m5
- **Class:** SSRF / information disclosure
- **Affected:** See advisory
- **Fixed:** See advisory
- **Severity:** Medium, CVSS 5.3
- **Published:** 2026-06-23
- **Category:** JSON library

## Details

Deserializing an `InetSocketAddress` resolves the host name immediately, letting attacker input trigger DNS requests.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-54514
- https://github.com/advisories/GHSA-hgj6-7826-r7m5
