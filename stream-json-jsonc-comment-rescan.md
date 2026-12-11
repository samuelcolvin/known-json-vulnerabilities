# stream-json: JSONC comment rescan is quadratic

- **Library:** stream-json
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-104182, GHSA-hqr4-qq8f-hg3x
- **Class:** Algorithmic complexity (CWE-407)
- **Affected:** ≤ 3.5.0
- **Fixed:** 3.6.0
- **Severity:** Medium, CVSS 6.2
- **Published:** 2026-10-01
- **Category:** JSON library

## Details

The JSONC parser and verifier rescan comments that span input chunks, stalling the event loop. The plain JSON parser is not affected.

## Sources

- https://www.thehackerwire.com/vulnerability/CVE-2026-104182/
- https://nvd.nist.gov/vuln/detail/CVE-2026-104182
- https://github.com/advisories/GHSA-hqr4-qq8f-hg3x
