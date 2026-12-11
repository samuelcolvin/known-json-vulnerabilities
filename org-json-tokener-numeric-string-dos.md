# org.json (JSON-java): Unbounded numeric string DoS in JSONTokener

- **Library:** org.json (JSON-java)
- **Ecosystem:** Java
- **IDs:** CVE-2026-59171, GHSA-ghc9-756g-vrcv
- **Class:** Resource exhaustion / DoS
- **Affected:** >= 20150729 to < 20260719
- **Fixed:** 20260719
- **Severity:** Medium, CVSS 5.9
- **Published:** 2026-11-09
- **Category:** JSON library

## Details

`JSONTokener` accepts numeric strings of unbounded length, and converting them costs enough CPU to deny service.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-59171
- https://github.com/advisories/GHSA-ghc9-756g-vrcv
