# jackson-core: Incomplete fix for CVE-2026-18401 with chunked digits

- **Library:** jackson-core
- **Ecosystem:** Java
- **IDs:** CVE-2026-68494, GHSA-r7wm-3cxj-wff9
- **Class:** Resource exhaustion / DoS
- **Affected:** See advisory
- **Fixed:** 2.18.8, 2.21.4, 3.1.4
- **Severity:** High, CVSS v4 8.7
- **Published:** 2026-07-21
- **Category:** JSON library

## Details

Splitting a long number across many input chunks to the async parser gets around the length check added for CVE-2026-18401.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-68494
- https://github.com/advisories/GHSA-r7wm-3cxj-wff9
