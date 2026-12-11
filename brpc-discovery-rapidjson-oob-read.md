# Apache bRPC (RapidJSON-based): OOB read in the Discovery response parser

- **Library:** Apache bRPC (RapidJSON-based)
- **Ecosystem:** C++
- **IDs:** CVE-2026-87849
- **Class:** OOB read
- **Affected:** < 1.18.0
- **Fixed:** 1.18.0
- **Severity:** Medium, CVSS 4.3
- **Published:** 2026-10-21
- **Category:** JSON parser embedded in another project

## Details

bRPC's Discovery naming-service parser, built on RapidJSON, reads out of bounds on crafted responses.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-87849
