# ujson: Memory leak parsing integers outside the 64-bit range

- **Library:** ujson
- **Ecosystem:** Python
- **IDs:** CVE-2026-32874, GHSA-wgvc-ghv9-3pmm
- **Class:** Memory leak / DoS
- **Affected:** 5.4.0 to 5.11.0
- **Fixed:** 5.12.0
- **Severity:** High, CVSS 7.5
- **Published:** 2026-03-17
- **Category:** JSON library

## Details

Parsing an integer outside [-2^63, 2^64-1] leaks memory, even when the parse is rejected. Repeated requests exhaust memory.

## Sources

- https://github.com/ultrajson/ultrajson/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-32874
- https://github.com/advisories/GHSA-wgvc-ghv9-3pmm
